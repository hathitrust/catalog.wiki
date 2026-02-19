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
