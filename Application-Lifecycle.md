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

**Purpose:** Register a global PEAR error mode so any `PEAR::raiseError(...)` 
is routed to `handlePEARError()` instead of the default PEAR behavior, and then the error template is displayed. 

Although we migrated away from PEAR, PEAR-style error objects are still part of the runtime. To remove this, we must replace remaining `PEAR::raiseError/isError` paths with exceptions (or another error strategy) and update callers accordingly. `PEAR::raiseError/isError` is still used in `service/search/Home.php` and `sys/Solr.php`.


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
2. Loads database credentials from `config/authspecs.yaml` via `AuthSpecs::singleton()`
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

**Firebird** is currently the only active theme, but in the past, we have used the multi-theme functionality to switch between themes. You can explore the repository with the front-end components at [GitHub - hathitrust/firebird-common](https://github.com/hathitrust/firebird-common/).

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
  "u": true/false,
  "r": ["role1"], // e.g. a role could be "r":{"resourceSharing":false}
  "x": 0,  // emergency access flag
  "providerName": "Member Institution Name",
  "mapped_institution_code": "ins_code"
}
```
* `u` should be a boolean indicating whether the user has an elevated role enabled. Let’s say I’m a user with a resource-sharing role. When I first log in, that role is available but not activated, so `u` is `false`. When I switch my role to Resource Sharing, `u` becomes `true`.

* `r` has some similar information about roles. If I log in but haven’t activated my role, then it looks like `"r":{"resourceSharing":false}`, and when I switch roles, that changes to `true`. This object never contains more than one role because a user can only have one role at a time (for now).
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

