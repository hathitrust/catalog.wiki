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


