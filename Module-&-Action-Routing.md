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