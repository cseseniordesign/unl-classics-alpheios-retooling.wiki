## 6. Editor Page -- Detailed Guide
 
### 6.1 Layout Overview
 
The editor has three distinct areas:
 
- **Header** — navigation and action buttons
- **Sentence strip** — clickable word tokens for the current sentence
- **Tool panel** — left sidebar with tabbed annotation tools
 
<img width="1000%" height="600%" alt="image" src="https://github.com/user-attachments/assets/e58d35f8-5246-42c7-b0dc-6cbc3b84a25c" />
 
### 6.2 Header: Navigation Controls
 
| Control | Action |
|---|---|
| ⏮ Double back arrow | Jump to first sentence |
| ◀ Single back arrow | Go to previous sentence |
| Dropdown selector | Jump to any sentence; shows sentence number and a preview of its contents |
| ▶ Single forward arrow | Go to next sentence |
| ⏭ Double forward arrow | Jump to last sentence |
 
<img width="493%" height="57%" alt="image" src="https://github.com/user-attachments/assets/030c8ac4-5278-451a-9201-e613d097ef2c" />
 
### 6.3 Header: Action Buttons

<img width="378%" height="61%" alt="image" src="https://github.com/user-attachments/assets/32b0bd82-fce4-4df2-a98f-6826075ef76b" />
 
| Button | Behaviour |
|---|---|
| Save | Downloads the current treebank as an `.xml` file — **save before exiting** |
| Undo | Undoes structural changes in reverse order; does not affect other changes |
| Redo | Redoes undone structural changes in order; does not affect other changes |
| Questions | Opens the in-app help modal (`questions.html`) covering navigation, editing, and view options |
| Tree compare | Opens the tree comparison page. To use, click the compare button and input the 6 digit code given to you by your instructor. see [comparison meanings](https://github.com/cseseniordesign/unl-classics-alpheios-retooling/wiki/Tree-Comparison-Page-%E2%80%90%E2%80%90-Detailed-Guide#73-visual-diff) for information into what the comparison is showing |
| Exit | Prompts for confirmation then clears session data and returns to the input page |

#### Adding an instructor tree for *'Tree compare'*

To add a new tree to the instructor set, prepare a valid treebank XML file with the standard <treebank> root element and set its code attribute to a unique 6-digit numeric string (e.g. code='004217') — this is the code you will distribute to students. Place the completed file in the instructorTrees/ folder at the project root, then open app/treebanking/ui/compareModal.js and add the file's basename to the INSTRUCTOR_TREE_FILES array near the top of the file (e.g. 'MyPassage_TEACHER.xml'). That one-line addition is all that is required; the modal will fetch and search the new file automatically the next time a student enters a matching code. The header line should look something like: `<treebank xml:lang="grc" version="1.5" direction="ltr" format="morphgrc" code='000000'>`
 
> **Important:** Ensure all work is saved before clicking **Exit**. Unsaved data
> will be lost.
 
### 6.4 Tool Panel: Treebank (Default Mode)
 
The default view when no tool tab is active. Displays a summary of the current
selection state and selection-management buttons:
 
- **None** — clears all current selections
- **Unused** — selects and highlights all words with no assigned head ("unhung" words)
- **Highlight** — highlights unhung words without adding them to the batch selection
 
<img width="963%" height="271%" alt="image" src="https://github.com/user-attachments/assets/df6db173-1f08-4438-8c37-7e4fdef5f5ee" />

<img width="284%" height="60%" alt="image" src="https://github.com/user-attachments/assets/abf3c378-2e53-4d41-bc55-ef6964dadb9b" />

 
### 6.5 Tool Panel: Morph
 
Annotate the morphology of individual words.
 
1. Click the **Morph** tab
2. Click a word token — the panel populates; for Greek and Latin, Morpheus is queried automatically
3. Adjust the **Part of Speech** dropdown and any attribute dropdowns (case, number, gender, tense, mood, voice, degree)
4. Confirm to apply
 
**Cog icon options:**
- **Preselect** — automatically assigns every word in the sentence the first morphology candidate from the configured service
- **Alternate Morph** — allows entry of an alternative morphology microservice URL
 
<img width="976%" height="790%" alt="image" src="https://github.com/user-attachments/assets/513083bf-8be2-4bc4-a3fd-4e924400b5a8" />

<img width="936%" height="504%" alt="image" src="https://github.com/user-attachments/assets/b29c8afe-9e18-4b06-adad-a07ebae1aa85" />

 
### 6.6 Tool Panel: Relation
 
Assign dependency relation labels between words.
 
1. Click the **Relation** tab
2. Click the **child** word - it is highlighted
3. A relation label menu appears; select the label — the arc and label update immediately above the word in the sentence strip
 
**Cog icon options:**
- **Advanced Mode** - when multiple words are selected via the Selector or multiple select (ctrl+click), an option appears to assign all selected words the same relation at once
- **Highlight Unassigned** - Highlights all words in the sentence and the tree that are not assigned a relation tag
 
<img width="977%" height="562%" alt="image" src="https://github.com/user-attachments/assets/250f7fec-5e9f-4c7d-b414-e4810fdf5acf" />
 
### 6.7 Tool Panel: aT (Artificial Token)
 
Add a word to the tree that does not appear in the original text (e.g. an implied verb).
 
1. Click the **aT** tab
2. Enter the word to be added
3. Select the **Insertion Point** (where in the word sequence the token should appear)
4. Click **Add token**
 
<img width="967%" height="876%" alt="image" src="https://github.com/user-attachments/assets/71f4f53b-62e8-442e-bbdb-099aaa5cee55" />
 
### 6.8 Tool Panel: Selector
 
Search for and batch-select tokens across the sentence.
 
1. Click the **Selector** tab
2. Enter a *token*, *form*, or *label* to search by
3. Matching words are highlighted; click individual words to deselect them from the batch
 
<img width="970%" height="824%" alt="image" src="https://github.com/user-attachments/assets/46aaeb53-8401-4dd0-9fb6-3b7112e5f6ea" />
 
### 6.9 Tool Panel: Sentence
 
Merge or split sentences in the treebank.
 
**To merge:**
1. Click the **Sentence** tab
2. Select the sentence to append to the current sentence
3. Click **Merge sentences**
 
**To split:**
1. Click the **Sentence** tab
2. Select a word that will become the last word before the split point
3. Click **Split sentences**
 
<img width="968%" height="845%" alt="image" src="https://github.com/user-attachments/assets/055b8d8d-5590-489d-86c6-ee73753913e9" />
 
### 6.10 Tool Panel: XML
 
View and directly edit the raw ALDT XML for the current sentence.
 
1. Click the **XML** tab
2. Click **Edit XML**
3. Make changes in the text area
4. Click **Confirm** — the XML is validated against the schema before being applied
 
<img width="970%" height="1269%" alt="image" src="https://github.com/user-attachments/assets/6679d25b-e9dd-41d9-8193-67028dbb1b85" />
 
### 6.11 Autosave and Manual Save
 
- Every structural edit is automatically serialized back to XML and written to `localStorage` — no manual action needed during a session
- The **Save** button triggers a file download of the full treebank as `.xml`
- On **Exit**, `localStorage` is cleared — download before exiting to keep your work

### 6.12 Hot Keys
 
| Key | Action |
|---|---|
| `Esc` | Clears the current selection, including batch selections. Does nothing if a modal is open |
| `W` | Moves selection forward to the next word. Starts at the first word if nothing is selected; wraps around at the end. Disabled when a modal is open, the XML tab is active, or a batch selection is active |
| `E` | Moves selection backward to the previous word. Starts at the last word if nothing is selected; wraps around at the beginning. Disabled when a modal is open, the XML tab is active, or a batch selection is active |
| `1` | Opens the Morph tab |
| `2` | Opens the Relation tab |
| `3` | Opens the aT tab |
| `4` | Opens the Selector tab |
| `5` | Opens the Sentence tab |
| `6` | Opens the XML tab |
| `Ctrl+Z` / `Cmd+Z` | Undo the last structural edit |
| `Ctrl+Shift+Z` / `Cmd+Shift+Z` | Redo the last undone structural edit |
| `Ctrl+S / Cmd+S` | Save the treebank that is open in the editor |
| `Right-click` (tree node) | Opens a mini menu to change the relation label of a node. Includes shortcut buttons to disconnect the node or connect it to root. On a trackpad, use a two-finger click |

---