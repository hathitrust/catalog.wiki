# HathiTrust Catalog Application Lifecycle Documentation

**Version:** 1.0
**Date:** November 17, 2025
**Application:** HathiTrust Digital Library Catalog (VuFind-based)

How to run the playwright tests updating Firebird before

```rm -rf firebird-common
git clone git@github.com:hathitrust/firebird-common.git
docker compose run firebird npm i
docker compose run firebird 
docker compose build
docker compose run --rm playwright
```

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

It is implemented in sys/HTStatus.php its primiry purpose is to decode and expose user authentication and authorization details stored in the `HTstatus` cookie.

1. **User Authentication** 
   - The user authenticates is via Shibboleth SSO and it is external to the application.
   - No user management in catalog application

2. **Session Initialization** 

   - In index.php the HTStatus cookie is used to instantiate the object HTStatus. object properties
       └─> Sets defaults for unauthenticated users
   - HTStatus object storage user details, such as:
       - institution_code: The user's home institution.
       - display_name: The user's name.
       - affiliation: The user's role (e.g., member, imposter, etc.).
       - auth_type: The method of authentication (e.g., Shibboleth). 
   - Calculate is the user has Emergency Temporary Access Service (ETAS):
       - the function `determine_emergency_access` check the x flag in the cookie to determine if the user has "Emergency Access".
       - The property `$htstatus->emergency_access` is used by RecordUtils to determine if restricted items should be viewable.

3. ** Access Control **
 
   HathiTrust's access control model has the responsibility to determine which information will be display to the user. The `$htstatus` object, defined in `index.php` acts as a global singleton used by other services (like `services/Record/RecordUtils.php`). Access control is computed in PHP and passed to the template, so templates do not make decisions, they only display what PHP has already determined the user can see.

For example, `RecordUtils` uses it to check if an item is "held by the user's institution" or if specific roles (like `resourceSharing`) are active, which directly dictates whether full-text links are displayed to the user.

HTStatus.php is central to the logic that modifies search behavior and result labeling based on the user's authentication and authorization state.
Based on the user's authentication and authorization state staged at `$htstatus` the application dynamically expand "Full Text" results to include items that are temporarily accessible to the specific user (e.g., via Emergency Temporary Access Service - ETAS).

Scenario 1: Modifying the "Full Text" Facet Filter (Search Logic)

   When a user selects the "Full text" facet in the search interface, $htstatus is used to intercept and rewrite the Solr query to include restricted items that the user is authorized to see.

  - File: `sys/Solr.php`
  - Method: `filterComponents` and `fulltext_filter_add_etas_or_resource_sharing`
  - Mechanism:
    
    1. The code checks if the user is filtering by `ht_availability: "Full text"`.
    2. It accesses the global `$htstatus` object.
    3. If `$htstatus->emergency_access` or `resourceSharing` is active, it virtually "rewrites" the definition of "Full text" for that query.
    4. It appends an OR clause to the Solr filter to include items held by the user's institution (`print_holdings:<institution_code>`).

Scenario 2: Labeling Individual Results (Display Logic)

   `$htstatus` is used to determine the specific access level for each individual record returned, enabling the "Emergency Access" labels and full-text links.

  - File: `services/Record/RecordUtils.php`
  - Method: `ht_link_data_from_json`
  - Mechanism: 
   
   1. For every search result, `RecordUtils` calculates display flags.
   2. It uses `$htstatus->emergency_access` combined with the record's holdings via `is_held_by_user_institution` (which checks `$htstatus->institution_code`).
   3. It sets the `is_emergency_access` flag on the result object.
   4. The Smarty templates (e.g., `view.tpl`, `list-list.tpl`) use this flag to render the appropriate label and effectively authorize the click-through.

#### Search components
- Search is started on `index.php`

In `services/Search/SearchStructure.php` is created a `SearchStructure` object to maps the UI fields to the Solr fields. The structure is stored on the variable `$ss`. These class is responsible to extract from the URL the parameters used to create the Solr query.

```e.g. https://catalog.hathitrust.org/Search/Home?adv=1&setft=true&ft=ft&**lookfor**%5B%5D=table&**type**%5B%5D=all
extract `lookfor`=table and `type`=all. The value in lookfor is use to create the `q` parameter of Solr query.
```
* type could be title, author, subject, ISBN, ISSN, OCL, Publisher, Series title. all is all the fields.

The output of `services/Search/SearchStructure.php` is the variable `$ss` that is used in `sys/Solr.php` to create the Solr query.

See below some examples of `$ss`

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

`sys/Solr.php` has the following responsibilities:

* Implementing two search module
  1. `edismax`: The edismax search method uses the function `dismaxSearchArguments` to retrieve the config data from [conf/dismaxsearchspecs.yaml](https://github.com/hathitrust/catalog/blob/main/conf/dismaxsearchspecs.yaml).
  2. `standard`: The standard search method uses the function `searchArguments` to retrieve the fields from the config file [conf/searchspecs.yaml](https://github.com/hathitrust/catalog/blob/main/conf/searchspecs.yaml) 
  - In the searchspecs config files are defined the searchable fields.
  - The functions `dismaxSearchArguments` and `searchArguments` create the `$args` variable based on the passed `SearchStructure`, `$args` is an array of (key, value) duplex used to build the Solr query. The Solr fields created in these functions are `q, pf, qf, pf1, qt and mm`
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
- The function `standardSearchComponents()` implements the process to build the Solr string query. The function `build_and_or_onephrase()` generates variations of queries value like below. This function is also responsible to 1) remove illegal characters e.g. /, {, }, 2) tokenize the search string  


```{
    "onephrase": "\"political economy drama\"",
    "and": "political AND economy AND drama",
    "or": "political OR economy OR drama",
    "asis": "political economy drama",
    "compressed": "politicaleconomydrama",
    "exactmatcher": "politicaleconomydrama",
    "emstartswith": "politicaleconomydrama*"
}
```

And the function `__buildQueryString()` will frames the Solr query string considering the weights defined for each searchable field based on the config files:

`“title_ab:(politicaloreconomydrama)^25000 OR title_a:(politicaloreconomydrama)^15000”`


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

#### Tokenize search string - `Solr.php/tokenizeInput()`

Based on a regular expression splits the user search string into tokens. Quoted phrases are preserving as well as other non-space sequence. 
Iterate tokens in order building `$newWords`. If the current token is exactly `OR`, `AND`, or `NOT` and there is at least one existing token in `$newWords`, the code appends `<OP>` `<nextToken>` to the last entry in `$newWords` and skips the next token (increments `$i`).
Otherwise the token is added as a new element of `$newWords`.
Effect: `['alpha', 'OR', 'beta'] → ['alpha OR beta']`.

* Establishing the connection to Solr server. Instantiate `SolrConnection()` that is implemented in `sys/SolrConnection.php`
* Calling the function `send(args)`, that receives the `$args` parameter to query Solr and returns Solr response through `HTTP_Request2` library. The Solr URL is defined in `conf/solrURL.ini`. 

#### Full-Text Filter
```php
// When ?ft=ft is set
$solrQuery .= ' AND rights:(1 OR 2 OR 3 OR 4 OR 5 OR 6 OR 7 OR 8)';
// Only items with downloadable full text
```

**Rights Codes:**
```
1 = Public domain
2 = Public domain (Google)
3 = Creative Commons
4 = CC BY
5 = CC BY-SA
6 = CC BY-ND
7 = CC BY-NC
8 = CC BY-NC-SA
(etc. - see HathiTrust rights attribute spec)
```

### 3. Record Display Rules

```php
// In services/Record/Home.php
if (/* user has access */) {
  // Show full record + link to full text
} else {
  // Show bibliographic metadata only
  // Display access message
}
```

**Factors Determining Access:**
1. Rights attribute of item
2. User's geographic location
3. User's institutional affiliation
4. Emergency access status

### 4. Export Rules

Available formats (`services/Record/Export.php`):
- **MARC** (original cataloging record)
  1. function: displayMARC() retrieve `fullrecord` field from Solr 
  2. URL: https://catalog.hathitrust.org/Record/000596326.marc
- **BibTeX** (citation management)
- **EndNote** (citation management) -  endnoteRIS()
- **RIS** (citation management)
- **RefWorks** (citation management)
  1. Access via `HTTP_Request` to https://refworks.proquest.com/learn-more/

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
  - `get($var)` - Retrieve data
  - `delete($var)` - Remove data
  - `write()` - Persist to database
  - `kill()` - Destroy session

#### 4. **Solr.php** (sys/Solr.php)
- **Purpose:** Solr search interface
- **Key Methods:**
  - `__construct($host, $index)` - Connect to Solr
  - `search($query)` - Execute search
  - `buildQuery()` - Construct Solr query
  - `getRecord($id)` - Fetch single record

#### 5. **SolrConnection.php** (sys/SolrConnection.php)
- **Purpose:** HTTP client for Solr
- **Uses:** HTTP_Request2 (PEAR)
- **Key Methods:**
  - `query($url)` - Execute HTTP request
  - Response parsing and error handling

#### 6. **HTStatus.php** (sys/HTStatus.php)
- **Purpose:** HathiTrust authentication status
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

All controllers extend base `Action` class (if it existed):
```php
class Home extends Action {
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

#### services/Record/

- **Home.php** - Record display
- **Export.php** - Citation export formats
- **RecordUtils.php** - Record utility functions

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
// index.php line 345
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

### Recommendations

1. Implement proper input validation/sanitization
2. Add CSRF tokens to forms
3. Use parameterized queries throughout
4. Implement Content Security Policy headers
5. Regular security audits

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


