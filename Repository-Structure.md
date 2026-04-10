## 2. Repository Structure
 
```
/
├── index.html              Input / landing page
├── treebanking.html        Main editor page
├── gs.html                 Tree comparison page
├── questions.html          In-app help modal content
├── main.js                 Editor bootstrap and top-level event wiring
├── treebanking.css
├── inputPage.css
├── package.json
├── jest.config.js
├── instructorTrees/         Folder for inputting trees to be graded against that contain a 6 digit lookup code
└── app/
    └── treebanking/
        ├── aT/             Artificial Token utility
        ├── configs/        Source Arethusa JSON configs (relations, morph attributes)
        ├── dist/           Compiled tagset JSON files consumed at runtime
        ├── gs/             Tree comparison modules
        ├── input/          Input page logic (language settings, tokenizer, compare)
        ├── libs/           Vendored libraries (xmllint-wasm WebAssembly bundle)
        ├── morph/          Morphology tool (editor UI, Morpheus API, lexicon)
        ├── relation/       Dependency relation tool
        ├── schemas/        ALDT XML schema files for validation
        ├── table/          Table view renderer
        ├── tags/           Tagset registry, config loader, store, selector UI
        ├── tests/          Jest unit tests
        ├── tree/           D3.js tree renderer and tree manipulation utilities
        ├── ui/             Navigation, sentence display, hotkeys, modals
        └── xml/            XML parsing, loading, saving, undo, tokenizer, selector
```