# HathiTrust Catalog Application Lifecycle Documentation

**Version:** 1.0
**Date:** November 17, 2025
**Application:** HathiTrust Digital Library Catalog (VuFind-based)

---



## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Application Lifecycle](#application-lifecycle)
3. [Request Flow](#request-flow)
4. [Business Rules & Logic](#business-rules--logic)
5. [Core Components](#core-components)
6. [Data Flow & Integrations](#data-flow--integrations)
7. [Session & Authentication](#session--authentication)
8. [Module & Action Routing](#module--action-routing)

---

## Architecture Overview

### System Type
- **Framework:** [VuFind-](https://vufind.org/vufind/) (Villanova University Find) - PHP search framework
- **Pattern:** Front Controller + Module/Action MVC
- **Primary Purpose:** Digital library catalog search interface for HathiTrust
- **Search Engine:** Apache Solr
- **Template Engine:** Smarty 3
- **Session Management:** Custom database-backed sessions (DSession)

### Technology Stack
```
┌─────────────────────────────────────────┐
│         User Browser (HTTP/HTTPS)       │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼───────────────────────────────────────┐
│             Web servers                                |
│        Development - Nginx (Reverse Proxy) + PHP-FPM   |           
│       Production  - Apache + mod_php                   |
└────────────────┬───────────────────────────────────────│
                 │
┌────────────────▼────────────────────────┐
│                PHP 8.4                  │
│    ┌──────────────────────────────┐     │
│    │    index.php (Entry Point)   │     │
│    │    ├─ Module/Action Router   │     │
│    │    ├─ Services Layer         │     │
│    │    └─ System Classes (sys/)  │     │
│    └──────────────────────────────┘     │
└────────────────┬────────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼──────┐ ┌──▼──────┐ ┌──▼────────┐
│  Solr    │ │  MySQL  │ │  GeoIP    │
│ (Search) │ │(Session)│ │(Location) │
└──────────┘ └─────────┘ └───────────┘
```

---

## Application Lifecycle

### Phase 1: Bootstrap & Initialization

**Entry Point:** `index.php` (line 1)

#### Step 1.1: Environment Setup
```php
// index.php lines 21-27
ini_set('date.timezone', 'America/Detroit');
require_once 'vendor/autoload.php';
// Load core system libraries
```

**Purpose:** Initialize the PHP environment. Composer is the dependency manager used to define and install third-party code.

#### Step 1.2: Core Library Loading
```php
// index.php lines 26-36

require_once 'vendor/autoload.php'; // Automatically loads the classes and libraries required by Catalog
require_once 'sys/Interface.php'; // Smarty templating
require_once 'sys/Translator.php'; // i18n support - process to easily adapt to various languages and regions.
require_once 'sys/VFSession.php'; // Session management
require_once 'sys/HTStatus.php'; // HathiTrust auth status
require_once 'services/Record/RecordUtils.php';
require_once 'services/Search/SearchStructure.php'; // Mapping UI fields to Solr facet fields
require_once 'sys/SolrConnection.php'; // Solr client
require_once 'sys/Solr.php'; // Solr interface
require_once 'sys/GeoIP.php'; // Geo-location

```

**Purpose:** Load all required system classes before execution

#### Step 1.3: Global Error Handling Setup 
```php
// index.php line 42
PEAR::setErrorHandling(PEAR_ERROR_CALLBACK, 'handlePEARError');
```

**Purpose:** Global error handler for PEAR errors → displays error template

---

### Phase 2: Configuration Loading

#### Step 2.1: Base Configuration
```php
// index.php line 57
$configArray = parse_ini_file('conf/config.ini', true);
```

**Files Loaded:**
- `conf/config.ini` - Main configuration (sections: Site, System, Index, OpenURL, GeoIP, etc.)

#### Step 2.2: Host-Specific Configuration
```php
// index.php lines 51-65
$hn = $_SERVER['HTTP_HOST'];
if (isset($configArray[$hn])) {
  foreach ($configArray[$hn] as $key => $val) {
    $configArray['Site'][$key] = $val;
  }
}
```

**Business Rule:** Configuration overrides based on hostname
- Allows different settings for different domains pointing to the same codebase
- Example: `catalog.hathitrust.org` vs `test.catalog.hathitrust.org`

---

### Phase 3: Session Initialization

#### Step 3.1: Session Creation
```php
// index.php line 67
$session = VFSession::instance();
```

**What Happens:**
1. `VFSession::instance()` (sys/VFSession.php:28)
2. Loads auth specs from `config/authspecs.yaml` via `AuthSpecs::singleton()`
3. Calls parent `DSession::singleton()` with cookie/DB config
4. `DSession` (sys/DSession.php):
   - Checks for existing session cookie
   - If exists: loads session data from MySQL
   - If not: creates a new session with UUID, stores it in the database
   - Sets session cookie: `htcatalog` with HttpOnly flag

**Database Table:** `sessions`
```sql
CREATE TABLE vufind (
  id VARCHAR(255),
  cookie VARCHAR(255),
  expires INT,
  data TEXT
);
```

---

### Phase 4: Application Context Setup

#### Step 4.1: Interface (Templating) Setup
```php
// index.php lines 69-77
$authspecs = AuthSpecs::singleton();
$interface = new UInterface();
$interface->assign('machine', $_SERVER['SERVER_ADDR']);
$interface->assign('session', $session);
$interface->assign('regular_url', ...);
```

**UInterface (sys/Interface.php:24):**
- Extends the Smarty template engine
- Sets up template directories based on theme - `/catalog/interface/themes/firebird`
- Registers custom template functions: `translate`, `char`
- Assigns global variables (site config, paths, session)
- Loads Firebird manifest (if available)

---

### Phase 5: Geographic Location Detection

```php
// index.php lines 80-101
if (!$session->is_set('country')) {
  $geoip = new GeoIP($configArray['GeoIP']['path']);
  $country = $geoip->ip_to_iso($_SERVER['REMOTE_ADDR']);
  $session->set('country', $country);
  if ($country == 'US') {
    $session->set('inUSA', true);
  } else {
    $session->set('inUSA', false);
  }
}
```

**Business Rule: Geographic Control**
- **Purpose:** HathiTrust offers different access rights for users in the USA compared to international users. 
- The user's geographic location will simply influence which results are shown to them, based on where they are.
- Uses MaxMind GeoIP database
- Stores in session (only checked once per session)
- Can be overridden via `?intl=true` or `?intl=false` parameter

**Why This Matters:**
- Copyright restrictions differ by country
- Full-text shown results vary by location
- Affects search result filtering

---

### Phase 6: HathiTrust Authentication Status

```php
// index.php lines 1104-115
$htstatus = new HTStatus();
```

**HTStatus (sys/HTStatus.php):**
- Reads authentication from `HTstatus` cookie (set by Shibboleth/SSO)
- Contains institution affiliation, access level, and emergency access flags

**Cookie Structure (JSON):**
```json
{
  "institution_code": "ins_code",
  "auth_type": "Shibboleth",
  "displayName": "user_name",
  "affiliation": "member",
  "institution_name": "Member Institution Name",
  "u": "user_name@ins_code.edu",
  "r": ["role1", "role2"],
  "x": 0,  // emergency access flag
  "providerName": "Member Institution Name",
  "mapped_institution_code": "ins_code"
}
```

---

### Phase 7: System Availability Check --- **To Fix**: if we were to set System.available = false in the config, it would just be an error because there is no "unavailable.tpl" in the repository

```php
// index.php lines 139-142
if (!$configArray['System']['available']) {
    $interface->display('unavailable.tpl');
    exit();
}
```

**Business Rule:** Maintenance mode
- If `System.available = false` in config, show maintenance page
- Prevents any further processing

---

### Phase 8: Solr Configuration

```php
// index.php lines 130-133
if (isset($configArray['Index']['urlFile'])) {
  $configSolrURL = parse_ini_file("conf/" . $configArray['Index']['urlFile']);
  $configArray['Index']['url'] = $configSolrURL['url'];
}
```

**Purpose:** Dynamic Solr URL configuration
- Allows a separate file for Solr URL (security/deployment)
- Overrides `Index.url` from main config

---

### Phase 9: HathiTrust Collections Loading

```php
// index.php line 139
$HT_COLLECTIONS = eval(file_get_contents($configArray['Site']['facetDir'] . '/ht_collections.php'));
```

**Purpose:** Load HathiTrust collection metadata
- Used for faceting and filtering
- Maps collection IDs to human-readable names

---

### Phase 10: Internationalization (i18n)

```php
// index.php lines 144-151
if (isset($_POST['mylang'])) {
    $language = $_POST['mylang'];
    setcookie('language', $language, null, '/');
} else {
    $language = (isset($_COOKIE['language'])) ? $_COOKIE['language'] : $configArray['Site']['language'];
}
$translator = new I18N_Translator('lang', $language);
setlocale(LC_MONETARY, $configArray['Site']['locale']);
```

**Language Selection Priority:**
1. POST parameter `mylang`
2. Cookie `language`
3. Default from config
4. $translator is accessed via the global keyword in `sys/Interface.php` inside the translate function.
5. This `translate()` function is registered as a `Smarty plugin` in the UInterface constructor (sys/Interface.php line 55):

```php
$this->registerPlugin('function', 'translate', 'translate');
```

**Supported:** Multiple languages via translation files in `lang/` directory

---

### Phase 11: Security - XSS Prevention

```php
// index.php lines 197-208
foreach ($_REQUEST as $key => $val) {
  unset($_REQUEST[$key]);
  $key = preg_replace('/>/', '', $key);
  if (is_array($val)) {
    foreach ($val as $index => $v) {
      $val[$index] = preg_replace('/>/', '', $v);
    }
  } else {
    $val = preg_replace('/>/', '', $val);
  }
  $_REQUEST[$key] = $val;
}
```

**Security Rule:** Remove `>` character from all request parameters
- Prevents basic XSS attacks
- Applied globally to all `GET/POST/COOKIE` parameters
- **Note:** Crude approach, should be replaced with proper input validation

---

### Phase 12: Full-Text Only Mode

```php
// index.php lines 223-240
if (isset($_REQUEST['ft']) && $_REQUEST['ft'] == 'ft') {
  $interface->assign('is_fullview', true);
  $htftonly = true;
} else {
  $_REQUEST['ft'] = '';
  $interface->assign('is_fullview', false);
  $htftonly = false;
}

if (isset($_REQUEST['setft'])) {
  $session->set("htftonly", $htftonly);
}

if ($session->get('htftonly')) {
  $interface->assign('check_ft_checkbox', true);
}
```

**Business Logic: Full-Text Filtering**
- **`?ft=ft`** - Current search is full-text only
- **`?setft`** - Persist setting to session (sticky checkbox)
- **Purpose:** Allow users to limit searches to full-view content only

---

### Phase 13: Search Type Mapping -- **To Fix** - _That seems legacy code that could be removed_

```php
// index.php lines 249-270
if (isset($_REQUEST['searchtype'])) {
  $_REQUEST['type'] = $_REQUEST['searchtype'];
  $interface->assign('searchtype', $_REQUEST['searchtype']);
}

$ss = new SearchStructure();
if (count($ss->search) == 1) {
    $interface->assign('lookfor', $ss->search[0][1]);
    $interface->assign('type', $ss->search[0][0]);
}
```

**Purpose:** Map external search parameters (URL) to internal format
- `SearchStructure` Transform the input query into the structure used to build the Solr query
- Makes search parameters available to templates

---

### Phase 14: Module & Action Routing

```php
// index.php lines 278-280
$module = 'Search';
$module = (isset($_GET['module'])) ? $_GET['module'] : $module;
$action = (isset($_GET['action'])) ? $_GET['action'] : 'Home';
```

**Routing Pattern:**
```
URL: /Search/Home?lookfor=test
     └─────┘ └───┘
     module  action

Default: module=Search, action=Home
Each action is a PHP files organized inside folders that are the modules.  
```

**Available Modules:**
```
services/
├── Record/      # Individual record display
│   ├── Home.php
│   ├── Export.php
│   └── ...
└── Search/      # Search functionality
    ├── Home.php
    ├── Advanced.php
    └── ...
```

---

### Phase 15: Global Template Variables

```php
// index.php lines 389-301
$interface->assign('configArray', $configArray);
$interface->assign('userLang', $language);
$interface->assign('inst', $session->get('inst'));
$interface->assign('path', $configArray['Site']['url']);
$interface->assign('module', $module);
$interface->assign('action', $action);
$interface->assign('user', $user);
$interface->assign('uuid', $session->uuid);
$interface->assign('ru', new RecordUtils());
$interface->assign('unicorn_root', $configArray['Site']['unicorn_root']);
$interface->assign('handle_prefix', $configArray['Site']['handle_prefix']);
```

**Purpose:** Make key objects/data available to all templates

- Configuration
- Session data
- Routing info
- Utility objects (RecordUtils for record-specific logic)

---

### Phase 16: Controller Dispatch

```php
// index.php lines 308-318
if (is_readable("services/$module/$action.php")) {
    require_once "services/$module/$action.php";
    if (class_exists($action)) {
        $service = new $action();
        $service->launch();
    } else {
        PEAR::raiseError(new PEAR_Error('Unknown Action'));
    }
} else {
    PEAR::raiseError(new PEAR_Error("Cannot Load Action: module=$module, action=$action"));
}
```

**Dispatch Logic:**
1. Check if file exists: `services/{module}/{action}.php`
2. Require the file
3. Check if class `{action}` exists
4. Instantiate class: `new {action}()`
5. Call `launch()` method
6. If error: show error template (404)

**Example:**
```
URL: /Search/Home
File: services/Search/Home.php
Class: Home (extends Action)
Method: Home->launch()
```

---

## Request Flow

### Typical Search Request Flow

```
1. User visits: `/Search/Home?lookfor=science&type=AllFields`

2. BOOTSTRAP (`index.php`)
   ├─ Load config
   ├─ Initialize session (check cookie, load from DB)
   ├─ Detect geolocation (USA vs international)
   ├─ Load HT authentication status
   ├─ Set up templating engine
   └─ Route to module/action

3. ROUTING
   ├─ module = "Search"
   ├─ action = "Home"
   └─ Dispatch to `services/Search/Home.php`

4. CONTROLLER (Home class)
   ├─ setup()
   │   ├─ Create SearchStructure (`services/Search/SearchStructure.php`) that creates the variable `$ss` to store the mapping of UI fields to Solr query and facet fields
   │   └─ Connect to Solr (engine from config)
   └─ launch()
       ├─ Check if search parameters exist
       ├─ Call search() method
       │
       └─ search() - `sys/Solr.php`
           ├─ Parse search parameters (lookfor, type, filters)
           ├─ Apply business rules:
           │   ├─ Geographic filters (USA vs international)
           │   ├─ Institution-based access (from HTStatus)
           │   ├─ Full-text only filter (if enabled)
           │   └─ HathiTrust collection filters
           ├─ Build Solr query   
           ├─ Execute search via Solr class
           ├─ Process results:
           │   ├─ Pagination
           │   ├─ Facets
           │   └─ Format records
           │
           ├─ Assign to template
           └─ Display results template

5. VIEW (Smarty Template)
   ├─ Load `layout.tpl` (master template)
   ├─ Include search results template
   ├─ Render HTML
   └─ Send to browser

6. RESPONSE
   └─ HTML page with search results
```

---

## Business Rules & Logic

### 1. Authorization, Session Context and Access Control for the application

It is implemented in _sys/HTStatus.php_. Its primary purpose is to decode and expose user authentication and authorization details stored in the _HTstatus_ cookie.

1. **User Authentication** 
   - The user authenticates via Shibboleth SSO and it is external to the application.
   - No user management in catalog application

2. **Session Initialization** 

   - In _index.php_ the _HTStatus cookie_ is used to instantiate the object HTStatus. The object properties is set
       defaults for unauthenticated users.
   - HTStatus object storage user details, such as:
       - _institution_code_: The user's home institution.
       - _display_name_: The user's name.
       - _affiliation_: The user's role (e.g., member, imposter, etc.).
       - _auth_type_: The method of authentication (e.g., Shibboleth). 
   - Calculate is the user has _Emergency Temporary Access Service (ETAS)_:
       - the function `determine_emergency_access` check the `x` flag in the cookie to determine if the user has "Emergency Access".
       - The property `$htstatus->emergency_access` is used by RecordUtils to determine if restricted items should be viewable.

3. **Access Control**
 
   HathiTrust's access control model has the responsibility to determine which information will be display to the user. The `$htstatus` object, defined in `index.php` acts as a global singleton used by other services (like `services/Record/RecordUtils.php`). Access control is computed in PHP and passed to the template, so templates do not make decisions, they only display what PHP has already determined the user can see.

For example, `RecordUtils` uses it to check if an item is "held by the user's institution" or if specific roles (like `resourceSharing`) are active, which directly dictates whether full-text links are displayed to the user.

`HTStatus.php` manages search behavior and result labels based on user authentication and authorization. It dynamically expands "Full Text" results to include temporarily accessible items, such as via ETAS, based on `$htstatus`.

**Scenario 1: Modifying the "Full Text" Facet Filter (Search Logic)**

   When a user selects the "Full text" facet in the search interface, $htstatus is used to intercept and rewrite the Solr query to include restricted items that the user is authorized to see.

  - File: `sys/Solr.php`
  - Method: `filterComponents` and `fulltext_filter_add_etas_or_resource_sharing`
  - Mechanism:
    
    1. The code checks if the user is filtering by `ht_availability: "Full text"`.
    2. It accesses the global `$htstatus` object.
    3. If `$htstatus->emergency_access` or `resourceSharing` is active, it virtually "rewrites" the definition of "Full text" for that query.
    4. It appends an OR clause to the Solr filter to include items held by the user's institution (`print_holdings:<institution_code>`).

**Scenario 2: Labeling Individual Results (Display Logic)**

   `$htstatus` is used to determine the specific access level for each individual record returned, enabling the "Emergency Access" labels and full-text links.

  - File: `services/Record/RecordUtils.php`
  - Method: `ht_link_data_from_json`
  - Mechanism: 
   
    1. For every search result, `RecordUtils` calculates display flags.
    2. It uses `$htstatus->emergency_access` combined with the record's holdings via `is_held_by_user_institution` (which checks `$htstatus->institution_code`).
    3. It sets the `is_emergency_access` flag on the result object.
    4. The Smarty templates (e.g., `view.tpl`, `list-list.tpl`) use this flag to render the appropriate label and effectively authorize the click-through.

### 2. Search components

Find [here](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/2641395716/FTS+Catalog+search+operators) user-focused instructions for searching in Full Text Search and Catalog Search.

The Search module begins on `index.php`, with all the implementation details found in sys/Solr.php within the `simplesearch` function. On [this Miro board](https://miro.com/app/board/uXjVGYtwt4U=/?moveToWidget=3458764653213959185&cot=14), you'll find a helpful overview of how user input flows through the system, transforming into a Solr query.

In `services/Search/SearchStructure.php` is created a `SearchStructure` object to maps the UI fields to the Solr fields. The structure is stored on the variable `$ss`. These class is responsible to extract from the URL the parameters used to create the Solr query.

```e.g. https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&**lookfor**%5B%5D=table&**type**%5B%5D=all
extract `lookfor`=table and `type`=all. The value in `lookfor` is use to create the `q` parameter of Solr query.
```
* `type` could be `title, author, subject, ISBN, ISSN, OCL, Publisher, Series title`. `all` is all the fields.

The output of `services/Search/SearchStructure.php` is the variable `$ss` that is used in `sys/Solr.php` to create the Solr query. 

On [this confluence page](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/4300603404/Catalog+query+inventory#:~:text=Data%20Structure%20and%20Solr%20query) you will see a JSON representation of the PHP array/object created by SearchStructure class.

See below some examples of the object/array structure in PHP.

```// Sample $ss arrays as produced by _fillFromHash()

// 1) Single-term free-text search (type omitted -> 'all')
$ss1 = array(
    array('all', 'history of science')
);
// $ss1[0][0] == 'all'

// 2) Multi-term search: earlier elements include a boolean, final element has no boolean
$ss2 = array(
    array('title', 'Quantum Theory', 'and'),
    array('author', 'Planck', 'or'),
    array('all', 'relativity') // last element: no [2]
);
// $ss2[0][0] == 'title'

// 3) Mixed explicit/implicit types; code ensures the last entry's boolean is removed
$ss3 = array(
    array('subject', 'physics', 'and'),
    array('callnumber', 'QA76') // last element only two entries
);
// $ss3[0][0] == 'subject'
```

- **`sys/Solr.php` has the following responsibilities:**

* Implementing the search module based on the Solr standard parser.

  1. `standard`: The standard search method uses the function `searchArguments` to retrieve the fields from the config file [conf/searchspecs.yaml](https://github.com/hathitrust/catalog/blob/main/conf/searchspecs.yaml) 

  - In the `searchspecs config` files are defined the searchable fields.
  - The functions `dismaxSearchArguments` and `searchArguments` create the `$args` variable based on the passed `SearchStructure`, `$args` is an array of (key, value) duplex used to build the Solr query. The Solr fields created in these functions are `q` and `qf`
* Updating `$args` variable adding all the parameters used to query Solr. See below the format of `args`.

```[ ['qt', null]
,['fl', '*,score']
,['ps', 0]
,['q', '(title_ab:(economy)^25000 OR title_a:(economy)^150…title_top:(economy)^20 OR title_rest:(economy)^1)']
,['fq', 
      [ 
         "NOT ht_rightscode:\"tombstone\"",
         "NOT deleted:\"true\"",
         "ht_availability:\"Full text\""
      ]

]
,['start', 0]
,['rows', '100']
]
```
- The function `standardSearchComponents()` is designed to build and structure that prepares the input query to build different kind of Solr queries. Meanwhile, `build_and_or_onephrase()` offers a helpful string processing pipeline that involves different stages, guiding towards the creation of a clear semantic structure used to generate the Solr query.

1. Validate the input query (`validateInput` function). 

-  Apply different heuristics to determine is the input is valid or invalid.
   - Empty query, invalid garbage-only query
   - Unbalanced parentheses, quotes
   - Invalid boost syntax

2. Clean up invalid queries

- If the user input is invalid, there are some helpful functions available to remove characters that might cause Solr parser errors or field injection issues. This way, we can ensure everything runs smoothly and safely!

3. Tokenize valid input queries

- Based on a regular expression splits the user search string into tokens. Quoted phrases are preserving as well as other non-space sequence. 
Iterate tokens in order building `$newWords`. If the current token is exactly `OR`, `AND`, or `NOT` and there is at least one existing token in `$newWords`, the code appends `<OP>` `<nextToken>` to the last entry in `$newWords` and skips the next token (increments `$i`).
Otherwise the token is added as a new element of `$newWords`.

```
tokenizeInput('alpha OR beta'); --> ['alpha', 'OR', 'beta']
tokenizeInput('"table chair"~2 "wood table"~1'); --> ['"table chair"~2', '"wood table"~1']
```

4. Generate the semantic structure used to create the Solr query.

```   
     "onephrase":nature, and history,
      "and":"nature, AND and AND history",
      "or":"nature, OR and OR history",
      "asis":"nature, and history",
      "compressed":"nature,andhistory",
      "exactmatcher":"natureandhistory",
      "emstartswith":"natureandhistory*"}"
     
```

5- Check if there are especial characters in the semantic structure and escaped them. [Here](https://github.com/hathitrust/catalog/blob/main/docs/solr-escaping-definition.md) is a document explaining the Solr Escaping definition implemented on this application.  

The function `__buildQueryString()` helps create the Solr query string by taking into account the weights and the specific Solr query for each searchable field, as defined in the configuration files (`config/searchspecs.yaml`).

For example, for `title_ab` and `title_a` the following weights and kind of query are defined on the config file.

```
title:
  title_ab:
  - [exactmatcher, 25000]
  title_a:
  - [exactmatcher, 15000]
```

See below how the input query, the weights and the kind of query are integrated to build the end Solr query.

```
[["q","(title_ab:(dannysstory)^25000 OR title_a:(dannysstory)^15000 OR titleProper:(dannysstory*)^8000 OR titleProper:("Danny's story")^1200 OR titleProper:("Danny's story")^120 OR title_topProper:("Danny's story")^600 OR title_topProper:("Danny's story")^60 OR title_restProper:("Danny's story")^400 OR title_restProper:("Danny's story")^40 OR series:("Danny's story")^500 OR series:("Danny's story")^50 OR series2:("Danny's story")^500 OR series2:("Danny's story")^50 OR title:("Danny's story")^30 OR title_top:("Danny's story")^20 OR title_rest:("Danny's story")^1)"],["fq",["NOT ht_rightscode:\"tombstone\"","NOT deleted:\"true\""]],["start",0],["rows",0]]
```

Below, you'll find examples of how the Solr queries look based on the different options available in the user interface — such as `all of these words`, `any of these words`, and `For this exact phrase`.

**For all of the words, title = “Political economy”** 

UI option=all of these words
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=**economic+political**&type%5B%5D=title
Solr query:
`q = (title_ab:(politicaleconomy)^25000 OR title_a:(politicaleconomy)^15000 OR titleProper:(politicaleconomy*)^8000 OR titleProper:("political economy")^1200 OR titleProper:(political AND economy)^120 OR title_topProper:("political economy")^600 OR title_topProper:(political AND economy)^60 OR title_restProper:("political economy")^400 OR title_restProper:(political AND economy)^40 OR series:("political economy")^500 OR series:(political AND economy)^50 OR series2:("political economy")^500 OR series2:(political AND economy)^50 OR title:(political AND economy)^30 OR title_top:(political AND economy)^20 OR title_rest:(political AND economy)^1)`

**For any of the words, title = “Political economy”**

UI option=any of these words
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=**economic+OR+political**&type%5B%5D=title
Solr query: 
`q = (title_ab:(politicaloreconomy)^25000 OR title_a:(politicaloreconomy)^15000 OR titleProper:(politicaloreconomy*)^8000 OR titleProper:("political OR economy")^1200 OR titleProper:(political OR economy)^120 OR title_topProper:("political OR economy")^600 OR title_topProper:(political OR economy)^60 OR title_restProper:("political OR economy")^400 OR title_restProper:(political OR economy)^40 OR series:("political OR economy")^500 OR series:(political OR economy)^50 OR series2:("political OR economy")^500 OR series2:(political OR economy)^50 OR title:(political OR economy)^30 OR title_top:(political OR economy)^20 OR title_rest:(political OR economy)^1)
        ))
`

**For this exact phrase, title = “Political economy”**

UI option: this exact phrase
URL: https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&lookfor%5B%5D=**%22economic+political%22**&type%5B%5D=title
Solr query:
`q = (title_ab:(politicaleconomy)^25000 OR title_a:(politicaleconomy)^15000 OR titleProper:(politicaleconomy*)^8000 OR titleProper:("political economy")^1200 OR titleProper:("political economy")^120 OR title_topProper:("political economy")^600 OR title_topProper:("political economy")^60 OR title_restProper:("political economy")^400 OR title_restProper:("political economy")^40 OR series:("political economy")^500 OR series:("political economy")^50 OR series2:("political economy")^500 OR series2:("political economy")^50 OR title:("political economy")^30 OR title_top:("political economy")^20 OR title_rest:("political economy")^1)
        )
`

On [this confluence page](https://hathitrust.atlassian.net/wiki/spaces/HAT/pages/4300603404/Catalog+query+inventory#:~:text=The%20Solr%20query%20is%20generated%20by%20the%20function%20rawSolrSearch%20in%20Solr.php.) you will see a JSON representation of the final query used on the function `rawSolrSearch` to access to the Solr server.

The function `rawSolrSearch` used the already created connection to the Solr server calling the function `send(args)`, that receives the `$args` parameter to query Solr and returns Solr response through `HTTP_Request2` library. The Solr URL is defined in `conf/solrURL.ini` and the `SolrConnection` class is implemented in `sys/SolrConnection.php`.

**Note**: In `Solr.php` there are some functions and config files that implemented the `edismax` search parser but it is not connected to the current workflow, so it is legacy code.

### 3. Record Display Rules

The logic to display records is split between a base controller (`Record.php`), a utility helper (`RecordUtils.php`), and specific view controllers (e.g., `Holdings.php`, `Details.php`).

**1. General Processing (`Record.php`)**

- Every record view inherits from `Record.php`. The constructor performs the following data preparation for every request:

    - **Record Retrieval**: Fetches the record from Solr using the ID or a "Merged Item Set" (if `mergesearch`  is requested).
         - function `getRecord` that call the function `simplesearch` using the same logic explained in the session Search Components.
         - Within `Record.php`, the constructor checks for `$_REQUEST['mergesearch']` to provide data to the `MergedItemSet` class, located in `sys/MergedItemSet.php`. This class acts as a lightweight coordinator that allows the catalog to treat multiple search criteria as a single merged result set, such as displaying combined records for a specific OCLC number. It constructs a Solr query that joins all search conditions with `OR`, requesting all matching records in one go. The `MergedItemSet` then presents a list of merged records, aiming to show aggregated holdings or metadata for the specified OCLC or similar identifier. In this process, all results containing the OCLC or other identifier in an identifier field should be retrieved. However, without inspecting the MARC records, it's difficult to confirm whether each record has the exact OCN value or if the value appears as part of another identifier.
    - **Redirects**: If the record has only 1 item and the request comes from OCLC, it automatically redirects the user to the handle URL.
    - **Basic Metadata**:
         - **Format/Language**: Extracted directly from Solr fields (format, language).
         - **Subjects**: Iterates through MARC fields 600, 610, 630, 650, 651, 655.
             - LC Subjects: If Indicator 2 is '0'.
             - Other Subjects: All other values.
         - **Editions**: (Currently returns null - legacy support for WorldCat APIs was removed).

    The field `fullrecord` is extracted from Solr and the function `getMarcRecord` implemented in `RecordUtils` uses it to split the MARC 520 fields.

**2. Detailed Display Rules (`RecordUtils.php`)**
This class contains the specific parsing logic used by the controllers:

- **Titles**:
    - Full Title: Concatenates all subfields from `a` to `z` in the `245 field`.
    - Long Title (Used for display): Extracts only subfields `a, b, d, e, f, g, k, n, p` from the `245 field`. It actively cleans trailing punctuation and whitespace.
- **Link Numbers (Identifiers)**:
    - HathiTrust/Google IDs: Extracts `974 $u`. Maps the namespace (e.g., mdp) to a "Google Prefix" (e.g., UOM) defined in a hardcoded array ($ns_google_prefix). Special handling exists for University of California IDs (UCAL).
    - OCLC: Extracts `035 $a` using a regex to match patterns like (oclc), ocm, ocn.
    - ISBN: Extracts `020 $a`, truncating the string at the first space.
- **HathiTrust Availability (Rights)**:
    - Determines if an item is "Full View" based on rights codes (e.g., pd, world, cc).
    - Includes logic for US-specific rights (pdus, icus), checking the user's country session variable.
    - Identifies "Tombstone" records (rights code nobody).

**3. View-Specific Logic**

The `services/Record/` folder contains specific files for different tabs/views. Most delegate the actual rendering to Smarty templates or XSLT:


| View Script | Responsibility | Display Method |
|---|---|---|
| `Home.php`| The default entry point.| Forwards directly to Holdings.php. |
| `Holding.php` | displayed as the "Holdings" tab. | Sets the page title (cleaning trailing punctuation) and renders `view-holdings.tpl`. Disables caching. |
| `Details.php` | The "MARC View" or "Technical Details". | XSLT Transformation: Loads the full MARCXML and transforms it using `services/Record/xsl/record-marc.xsl`. |
| `Description.php` | Descriptive metadata tab. | Renders `view-description.tpl`. |
| `Subjects.php` | Subject headings tab. | Renders `view-subjects.tpl`. |
| `Export.php` | Export functionality (EndNote, RefWorks). | Outputs raw text/XML headers and content directly (does not use a template). |

**4. Special Logic**

- MDL (Medical Digital Library) Records: In Record.php, the code checks MARC field 035 $a. If it starts with sdr-mdl, a flag $mdl is set to 1 and passed to the template.
- Google Link Generation: The googleLinks variable assigned to the template is a comma-separated string of identifiers generated by getLinkNums.

### 4. Export Rules

The `services/Record/Export.php` file defines the `Export` class, which serves as the controller responsible for generating and outputting bibliographic records in various citation formats.

Available citation formats (`services/Record/Export.php`):
- **MARC** (original cataloging record)
  1. function: `displayMARC()` retrieve `fullrecord` field from Solr 
  2. URL: https://catalog.hathitrust.org/Record/000596326.marc
- **BibTeX** (citation management)
- **EndNote** (citation management) -  `endnoteRIS()`
- **RIS** (citation management)
- **RefWorks** (citation management)
  1. Access via `HTTP_Request` to https://refworks.proquest.com/learn-more/

**How It Is Used**

- **Routing**: The class is invoked by the application's main controller (`index.php`) when a user requests an export URL.
- **URL Pattern**: `.../Record/<id>/Export?style=<format>`
- **Rewrite Rule**: The `.htaccess` file rewrites this path to: `index.php?module=Record&action=Export&id=<id>`, so `index.php` instantiates the Export class (mapping the action "Export" to the class name) and calls its `launch()` method.
- **Inheritance & Setup**: It extends the Record class (`services/Record/Record.php`). When instantiated, it inherits the 
`Record` constructor, which automatically retrieves the bibliographic record from `Solr` using the `id` from the request. This setup populates `$this->record` (raw data) and `$this->marcRecord` (parsed MARC object) before the export logic runs.

**How the Outputs Are Exposed**

The class does not return data to the caller. Instead, it directly outputs content to the HTTP response and terminates execution. The 
`launch()` method switches on the style GET parameter to determine the format:

_**EndNote (?style=endnote)**_: 

- Sets header: Content-type: application/x-inst-for-Scientific-info
- Calls `endnoteRIS()` to generate and echo an RIS-formatted string (parsed from `conf/risexport.yaml`).

_**RefWorks (?style=refworks)**_:

- Acts as a proxy/redirect. 
- It constructs a URL to refworks.com, sends a request using HTTP_Request2, and echos the response body directly to the user.

_**MARC (?style=MARC)**_:

- Simply echos request's internal full record string (`$this->record['fullrecord']`).

_**RefWorks Tagged MARC (?style=REF)**_:

- Sets header: Content-type: text/plain; charset=UTF-8
- Calls `refworksTaggedMarc()` to iterate through the MARC fields and echo them in a specific tagged format.

_**RDF (?style=RDF / default)**_:

- Sets header: Content-type: text/xml
- Uses PHP's `XSLTProcessor` to transform the MARC XML using `services/Record/xsl/record-rdf.xsl` and echos the resulting XML.

**Business Rule:** Exports always available (bibliographic data is public)

### 5. Generation record citation 
URL: https://catalog.hathitrust.org/Record/000596326/Cite
Available styles (`services/Record/Cite.php`):
- Create author list for MLA style 
- Create author list for APA style


### 6. Show similar records (`services/Record/Record.php`):

Using the function `getMoreLikeThis` in `Solr.php` to build and run a Solr "more like this" style query for the current record and returns a structured list of similar records. Record.php calls it and assigns the returned `['record']` array to the template as the "Similar Records" result.

**Input**: Takes the current record (usually the full record array/object) and the current record id.

**Process**: 
- Extracts representative fields from the record (title, authors, subjects, possibly isbn/issn or combined text) to use as the seed for similarity.
- Build a Solr MLT / similarity request
* Constructs Solr parameters such as mlt.fl (fields to compare), mlt.mintf, mlt.mindf, mlt.maxqt / rows, and possibly q or qf depending on whether it uses the MoreLikeThis handler or builds a manual similarity query.
* Escapes/quotes literal values (via quoteFilterValue) so user content or record text with \, " or ~ does not break the Lucene query.
* Adds filters such as NOT ht_rightscode:"tombstone", NOT deleted:"true", and excludes the current id (e.g. -id:"000000123").

**Output**:
- Sends the request to Solr, receives JSON results, and maps each hit to a minimal record structure (id, score, title/snippet and possibly other fields).Often returns an array like ['record' => [ ...hit records... ], 'numFound' => N] so callers can use ['record'].

**Business Rule:** For the current record should a list of a Similar records retrieved from Solr.

---

## Core Components

### System Classes (sys/)

#### 1. **Interface.php** (sys/Interface.php)
- **Purpose:** Smarty template engine wrapper
- **Extends:** Smarty
- **Key Methods:**
  - `__construct()` - Sets up template directories, registers functions
  - `assign()` - Assign variables to templates
  - `display()` - Render template

#### 2. **VFSession.php** (sys/VFSession.php)
- **Purpose:** Session management for VuFind
- **Extends:** DSession
- **Singleton Pattern:** `VFSession::instance()`
- **Key Methods:**
  - `instance()` - Get/create session instance
  - (Inherits from DSession: set, get, delete, is_set)

#### 3. **DSession.php** (sys/DSession.php)
- **Purpose:** Database-backed session storage
- **Storage:** MySQL `sessions` table
- **Key Features:**
  - UUID-based session IDs
  - HttpOnly secure cookies
  - Automatic session expiration
  - Data serialization
- **Key Methods:**
  - `singleton()` - Get/create session
  - `set($var, $val)` - Store data
  - `is_set($var, $val)` - Check existence
  - `get($var)` - Retrieve data
  - `delete($var)` - Remove data
  - `write()` - Persist to database
  - `kill()` - Destroy session

#### 4. **Solr.php** (sys/Solr.php)
- **Purpose:** Solr search interface
- **Key Methods:**
  - `__construct($host, $index)` - Connect to Solr
  - `simplesearch($query)` - Execute search
  - `standardSearchComponents()` - Construct Solr query
  - `getRecord($id)` - Fetch single record

#### 5. **SolrConnection.php** (sys/SolrConnection.php)
- **Purpose:** HTTP client for Solr
- **Uses:** HTTP_Request2 (PEAR)
- **Key Methods:**
  - `send($url)` - Execute HTTP request
  - Response parsing and error handling

#### 6. **HTStatus.php** (sys/HTStatus.php)
- **Purpose:** HathiTrust user access status
- **Data Source:** `HTstatus` cookie (set by Shibboleth SSO)
- **Key Properties:**
  - `$logged_in` - Boolean
  - `$institution_code` - Institution identifier
  - `$auth_type` - Authentication method
  - `$emergency_access` - Emergency access flag
  - `$mapped_institution_code` - Mapped institution for consortia

#### 7. **GeoIP.php** (sys/GeoIP.php)
- **Purpose:** IP geolocation
- **Database:** MaxMind GeoIP2
- **Key Methods:**
  - `ip_to_iso($ip)` - Get country code from IP

#### 8. **RecordUtils.php** (services/Record/RecordUtils.php)
- **Purpose:** Record-specific business logic
- **Key Methods:**
  - Access determination
  - Rights interpretation
  - Format detection
  - URL generation

### Service Controllers (services/)

#### Pattern: Action Class

All controllers (`service/Record/Record.php` and `service/Search/Home.php`) extend base `Action` class (if it existed):

```php
class Home extends Action { // `Search/Home.php`
    function setup() {
        // Initialize dependencies
    }

    function launch() {
        // Main entry point
    }

    // Additional methods for business logic
}
```

#### services/Search/

- **Home.php** - Search results page
- **Advanced.php** - Advanced search form
- **Reserves.php** - Course reserves
- **Suggest.php** - Autocomplete suggestions
- **SearchExport.php** - RSS feed generation
- **Error.php** - Error action

#### services/Record/

- **Home.php** - Record display
- **Export.php** - Citation export formats
- **RecordUtils.php** - Record utility functions
.
.
.

---

## Data Flow & Integrations

### 1. Solr Integration

```
┌──────────────────────────────────────────┐
│  Application (PHP)                       │
│  ┌────────────────────────────────────┐  │
│  │ Search Controller                  │  │
│  │  ├─ Build query                    │  │
│  │  └─ Call Solr class                │  │
│  └─────────────┬──────────────────────┘  │
│                │                          │
│  ┌─────────────▼──────────────────────┐  │
│  │ Solr.php (sys/Solr.php)            │  │
│  │  ├─ Add filters (geo, inst, ft)    │  │
│  │  ├─ Add facets                     │  │
│  │  └─ Call SolrConnection            │  │
│  └─────────────┬──────────────────────┘  │
│                │                          │
│  ┌─────────────▼──────────────────────┐  │
│  │ SolrConnection (HTTP_Request2)     │  │
│  │  └─ POST /solr/catalog/select     │  │
│  └─────────────┬──────────────────────┘  │
└────────────────┼──────────────────────────┘
                 │ HTTP
┌────────────────▼──────────────────────────┐
│ Apache Solr Server                        │
│  ├─ Parse query                           │
│  ├─ Search index                          │
│  ├─ Calculate facets                      │
│  └─ Return JSON results                   │
└───────────────────────────────────────────┘
```

**Query Example:**
```
POST /solr/catalog/select
{
  "q": "science",
  "fq": [
    "rights:(1 OR 2 OR 3 OR 4 OR 5)",  // Full-text filter
    "geoLocation:US"                     // Geographic filter
  ],
  "facet": "true",
  "facet.field": ["format", "language", "publishDate"],
  "start": 0,
  "rows": 20
}
```

### 2. Session Storage (MySQL)

```
┌──────────────────────────────────────────┐
│  User Browser                            │
│  Cookie: htcatalog=UUID.TIMESTAMP.HASH   │
└────────────────┬─────────────────────────┘
                 │ Session ID
┌────────────────▼─────────────────────────┐
│  PHP Application (DSession)              │
│  ├─ Read session cookie                  │
│  ├─ Query MySQL for session data         │
│  └─ Deserialize session data             │
└────────────────┬─────────────────────────┘
                 │ SQL Query
┌────────────────▼─────────────────────────┐
│  MySQL Database                          │
│  Table: sessions                         │
│  ├─ id: UUID                             │
│  ├─ cookie: htcatalog                    │
│  ├─ expires: UNIX timestamp              │
│  └─ data: serialized(array)              │
└──────────────────────────────────────────┘
```

**Session Data Example:**
```php
[
  'country' => 'US',
  'inUSA' => true,
  'htftonly' => false,
  'language' => 'en',
  // ... other session variables
]
```

### 3. Authentication Flow (HTStatus)

```
┌──────────────────────────────────────────┐
│  Shibboleth SSO / External Auth          │
│  (https://babel.hathitrust.org/Shibboleth)│
└────────────────┬─────────────────────────┘
                 │ Sets Cookie
┌────────────────▼─────────────────────────┐
│  Cookie: HTstatus (JSON)                 │
│  {                                       │
│    "institution_code": "umich",          │
│    "auth_type": "Shibboleth",            │
│    "displayName": "...",                 │
│    "x": 0  // emergency access           │
│  }                                       │
└────────────────┬─────────────────────────┘
                 │ Read by
┌────────────────▼─────────────────────────┐
│  HTStatus class (sys/HTStatus.php)       │
│  ├─ Parse cookie                         │
│  ├─ Extract institution code             │
│  ├─ Determine access level               │
│  └─ Make available to controllers        │
└──────────────────────────────────────────┘
```

### 4. GeoIP Detection

```
┌──────────────────────────────────────────┐
│  User Request (IP: 141.211.x.x)          │
└────────────────┬─────────────────────────┘
                 │
┌────────────────▼─────────────────────────┐
│  GeoIP class (sys/GeoIP.php)             │
│  └─ Query MaxMind database               │
└────────────────┬─────────────────────────┘
                 │
┌────────────────▼─────────────────────────┐
│  MaxMind GeoIP2 Database                 │
│  /usr/share/GeoIP/GeoIP2-Country.mmdb    │
│  └─ Returns: Country Code (US, CA, etc.) │
└────────────────┬─────────────────────────┘
                 │
┌────────────────▼─────────────────────────┐
│  Session Storage                         │
│  $session->set('country', 'US')          │
│  $session->set('inUSA', true)            │
└──────────────────────────────────────────┘
```

---

## Session & Authentication

### Session Lifecycle

1. **Session Creation:**
   - User visits site
   - No cookie exists
   - `DSession::__construct()` generates UUID
   - Session record created in MySQL
   - Cookie set: `htcatalog=UUID.TIMESTAMP.HASH`

2. **Session Persistence:**
   - User makes subsequent requests
   - Cookie sent with request
   - `DSession::__construct()` reads cookie
   - Session data loaded from MySQL
   - Session extended (expires updated)

3. **Session Data Storage:**
   ```php
   $session->set('country', 'US');      // Store
   $country = $session->get('country'); // Retrieve
   $session->delete('country');         // Remove
   ```

4. **Session Destruction:**
   ```php
   $session->kill(); // Deletes cookie and DB record
   ```

### Authentication System

**Two-Level Authentication:**

1. **Application-Level (VFSession)**
   - Managed by catalog application
   - Stores preferences, search history
   - Cookie: `htcatalog`

2. **HathiTrust-Level (HTStatus)**
   - Managed by Shibboleth SSO
   - Stores institutional affiliation, access rights
   - Cookie: `HTstatus`
   - **Separate authentication system** (not managed by catalog)

---

## Module & Action Routing

### URL Structure

```
https://catalog.hathitrust.org/Search/Home?lookfor=science&type=AllFields
                                    └─────┘ └───┘ └─────────────────────────┘
                                    module  action  parameters
```

### Routing Table

| URL Pattern | Module | Action | Controller | Purpose |
|-------------|--------|--------|------------|---------|
| `/` | Search | Home | services/Search/Home.php | Homepage/Search |
| `/Search/Home` | Search | Home | services/Search/Home.php | Search results |
| `/Search/Advanced` | Search | Advanced | services/Search/Advanced.php | Advanced search form |
| `/Record/Home` | Record | Home | services/Record/Home.php | Record display |
| `/Record/Export` | Record | Export | services/Record/Export.php | Citation export |

### Controller Structure

```php
// Example: services/Search/Home.php
class Home extends Action {

    function setup() {
        // Called first: initialize dependencies
        global $configArray;
        global $interface;

        $this->ss = new SearchStructure();
        $this->session = VFSession::instance();

        // Connect to Solr
        $class = $configArray['Index']['engine'];
        $this->db = new $class($configArray['Index']['url']);
    }

    function launch() {
        // Called second: main entry point
        $this->setup();

        if (isset($_GET['module']) && isset($_GET['action'])) {
            // Search request
            $this->search();
        } else {
            // Homepage
            $interface->display('home.tpl');
        }
    }

    function search() {
        // Business logic: execute search
        $results = $this->db->search($query);
        $interface->assign('results', $results);
        $interface->display('search-results.tpl');
    }
}
```

---

## Template Rendering

### Template Structure

```
interface/
├── themes/
│   ├── firebird/
│   │   ├── Record/ # Record display
│   │   ├── Search/ # Search display
│   │   ├── layout.tpl          # Master layout
│   │   ├── search_form.tpl          # Search form
│   │   ├── footer.tpl  # footer display
│   │   ├── header.tpl          # header display
│   │   └── ...
└── compile/                    # Compiled templates (cached)
```

### Template Flow

```
1. Controller assigns data:
   $interface->assign('results', $searchResults);
   $interface->assign('query', $searchQuery);

2. Set page template:
   $interface->setTemplate('search-results.tpl');

3. Render master layout:
   $interface->display('layout.tpl');

4. layout.tpl includes:
   {include file=$pageTemplate}

5. Template has access to:
   {$results}
   {$query}
   {$configArray}
   {$session}
```

---

## Configuration Files

### Main Configuration: conf/config.ini

```ini
[System]
available = true
debug = false

[Site]
url = https://catalog.hathitrust.org
theme = default
language = en
locale = en_US
facetDir = /app/catalog_facet_info

[Index]
engine = Solr
url = http://solr:8983/solr/catalog
urlFile = solr_url.ini

[GeoIP]
path = /usr/share/GeoIP/GeoIP2-Country.mmdb

[OpenURL]
url = https://...
```

### Additional Configs

- **conf/authspecs.yaml** - Session and authentication config
- **conf/solr_url.ini** - Solr URL override
- **conf/config.local.ini** - Local overrides (not in git)

---

## Key Business Logic Summary

### Access Control Matrix

| User Type | Location | Institution | Full-Text Access | Viewable Items |
|-----------|----------|-------------|------------------|----------------|
| Guest | International | None | ✗ | Public domain only |
| Guest | USA | None | ✓ (limited) | Public domain + Section 108 |
| Authenticated | International | Member | ✗ | PD + Institution holdings |
| Authenticated | USA | Member | ✓ | PD + Section 108 + Institution |
| Emergency Access | Any | Member | ✓ | PD + Section 108 + Institution + Expanded |

### Search Query Processing

1. **Parse user query** (SearchStructure)
2. **Apply filters:**
   - Geographic (if international: only PD)
   - Institution (if authenticated: add institution filter)
   - Full-text (if enabled: rights filter)
   - Collection (HathiTrust collections)
3. **Execute Solr query**
4. **Process results:**
   - Pagination
   - Facets
   - Highlighting
   - Access determination per item
5. **Render template**

---

## Error Handling

### PEAR Error Handler

```php
// index.php line 327
function handlePEARError($error, $method = null) {
    $interface = new UInterface();
    $interface->assign('error', $error);
    header('HTTP/1.1 404 Not Found');
    $interface->display('error.tpl');
    exit();
}
```

**Triggered By:**
- Missing controller file
- Invalid module/action
- PEAR library errors

---

## Development Notes

### Adding a New Controller

1. Create file: `services/{Module}/{Action}.php`
2. Define class: `class {Action} extends Action`
3. Implement methods:
   ```php
   function setup() { /* initialize */ }
   function launch() { /* entry point */ }
   ```
4. Access via: `/{Module}/{Action}`

### Adding Session Data

```php
$session = VFSession::instance();
$session->set('my_variable', $value);
$value = $session->get('my_variable');
```

### Adding Template Variable

```php
global $interface;
$interface->assign('my_var', $value);
// Available in template as: {$my_var}
```

---

## Security Considerations

### Current Security Measures

1. **XSS Prevention:** Strip `>` from all inputs
2. **Session Security:** HttpOnly cookies
3. **CSRF:** ❌ Not implemented
4. **SQL Injection:** ✅ PDO prepared statements in DSession
5. **Input Validation:** ⚠️ Minimal (only `>` removal)

---

## Performance Considerations

### Caching

- **Smarty Templates:** Compiled templates cached in `interface/compile/`
- **Session Data:** Database-backed (not file-based)
- **Solr:** No application-level caching (relies on Solr caching)

### Bottlenecks

1. **Database sessions:** Every request reads/writes MySQL
2. **GeoIP lookup:** Maxmind database read on first request
3. **Solr queries:** Network latency to Solr server

---

## Deployment Architecture

```
                    Internet
                        │
                        ▼
               ┌────────────────┐
               │  Load Balancer │
               └────────┬───────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
    ┌────▼───┐     ┌───▼────┐    ┌───▼────┐
    │ Nginx  │     │ Nginx  │    │ Nginx  │
    │   +    │     │   +    │    │   +    │
    │PHP-FPM │     │PHP-FPM │    │PHP-FPM │
    └────┬───┘     └───┬────┘    └───┬────┘
         │             │              │
         └─────────────┼──────────────┘
                       │
         ┌─────────────┼─────────────┐
         │             │             │
    ┌────▼────┐   ┌───▼────┐   ┌───▼────┐
    │  Solr   │   │ MySQL  │   │ Shibbo-│
    │ Cluster │   │Sessions│   │ leth   │
    └─────────┘   └────────┘   │  SSO   │
                               └────────┘
```

---

## Glossary

- **HathiTrust:** Digital library preserving millions of digitized books
- **ETAS:** Emergency Temporary Access Service (expanded access during COVID-19)
- **VuFind:** Open-source library discovery interface - [VuFind-](https://vufind.org/vufind/)
- **Solr:** Apache Solr search platform
- **Shibboleth:** SAML-based SSO authentication system
- **MARC:** Machine-Readable Cataloging (bibliographic record format)

---


