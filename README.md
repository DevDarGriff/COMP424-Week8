1) How to run:

     a) python -m http.server 4040
     b) open a web browser, enter "http://localhost:4040/index.html" into search bar.

2) Project Structure:

      project-root/
      │
      ├── index.html
      ├── styles.css
      ├── data/
      │   └── items.json
      │
      └── src/
          ├── main.js
          ├── api.js
          ├── state.js
          ├── render.js
          └── dom.js

3) Module List & Responsiblities:

      main.js:
        a) Entry point of application
        b) Wires up event listeners and initializes data loading.
        c) Uses functions from other modules but does not export anything.
   
      state.js:
        a) Centralized state management (single source of truth).
        b) Exports: state, setStatus, setItems, setQuery, setSelectedId,
           getVisibleItems, getSelectedItem
   
      render.js:
        a) Responsible for updating the UI based on state.
        b) Exports: render(), renderStatus(), renderError(), renderList(), renderDetail()
   
      api.js:
        a) Handles fetching and transforming data from items.json.
        b) Exports: loadItems()
   
      dom.js:
        a) Stores references to DOM elements.
        b) Exports: dom (object containing queried elements)

4) Testing After Refactor:
        a) App loads data successfully from items.json
        b) Loading state displays correctly
        c) Error state appears when fetch fails
        d) Retry button reloads data after failure
        e) Search input filters items correctly
        f) Filtered results update dynamically as user types
        g) Selected item persists when possible after filtering
        h) Clicking an item updates the detail view
        i) Default selection is set when data loads
        j) No console errors related to missing imports or undefined functions
