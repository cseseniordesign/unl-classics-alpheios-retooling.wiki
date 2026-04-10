## 8. Tagsets
 
### 8.1 Supported Tagsets
 
| ID | Label | Language | Status |
|---|---|---|---|
| `aldt-lat` | Ancient Language Dependency Treebank (Latin) | Latin | Stable |
| `aldt-grc` | Ancient Language Dependency Treebank (Greek) | Greek | Stable |
| `sg` | Smyth Grammar labels | Greek | Stable |
| `JMH` | JMH Ancient Greek | Greek | Stable |
| `ud` | Universal Dependencies | Multiple | Stable |
| `pedalion` | Pedalion Ancient Greek | Greek | Stable |
| `persian` | Persian morphology | Persian | Beta |
| `lyon-lat` | Lyon Latin | Latin | Beta |
| `lyon-grc` | Lyon Greek | Greek | Beta |
 
<img width="1049%" height="164%" alt="image" src="https://github.com/user-attachments/assets/95adf00a-5a02-45b0-92af-1644b321eff3" />

### 8.2 Adding a Custom Tagset
 
1. Create a relation config JSON in `app/treebanking/configs/arethusa.relation/`
2. Create a morphology attribute JSON in `app/treebanking/configs/arethusa.morph/`
3. Compile or hand-write a dist JSON combining both (following the format in `app/treebanking/dist/`)
4. Register the new entry in `app/treebanking/tags/tagsetRegistry.js
 
---