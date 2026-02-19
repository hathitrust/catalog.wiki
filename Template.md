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

## Template Flow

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