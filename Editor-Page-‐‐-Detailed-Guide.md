## 6. Editor Page -- Detailed Guide
 
### 6.1 Layout Overview
 
The editor has three distinct areas:
 
- **Header** — navigation and action buttons
- **Sentence strip** — clickable word tokens for the current sentence
- **Tool panel** — left sidebar with tabbed annotation tools
 
<img width="1250" height="700" alt="image" src="https://github.com/user-attachments/assets/c48e7bd0-59d3-48c6-8f9f-95a211040dd1" />
 
### 6.2 Header: Navigation Controls
 
| Control | Action |
|---|---|
| ⏮ Double back arrow | Jump to first sentence |
| ◀ Single back arrow | Go to previous sentence |
| Dropdown selector | Jump to any sentence; shows sentence number and a preview of its contents |
| ▶ Single forward arrow | Go to next sentence |
| ⏭ Double forward arrow | Jump to last sentence |
 
<img width="493" height="57" alt="image" src="https://github.com/user-attachments/assets/030c8ac4-5278-451a-9201-e613d097ef2c" />
 
### 6.3 Header: Action Buttons
 
| Button | Behaviour |
|---|---|
| Save | Downloads the current treebank as an `.xml` file — **save before exiting** |
| Undo | Undoes structural changes in reverse order; does not affect other changes |
| Redo | Redoes undone structural changes in order; does not affect other changes |
| Questions | Opens the in-app help modal (`questions.html`) covering navigation, editing, and view options |
| Tree compare | Opens the tree comparison page |
| Exit | Prompts for confirmation then clears session data and returns to the input page |
 
<img width="422" height="55" alt="image" src="https://github.com/user-attachments/assets/c7d7bcfc-9564-44c2-b737-0a76bd9cdd56" />

**UPDATE WHEN BUTTONS ARE CHANGED**
 
> **Important:** Ensure all work is saved before clicking **Exit**. Unsaved data
> will be lost.
 
### 6.4 Tool Panel: Treebank (Default Mode)
 
The default view when no tool tab is active. Displays a summary of the current
selection state and selection-management buttons:
 
- **None** — clears all current selections
- **Unused** — selects and highlights all words with no assigned head ("unhung" words)
- **Highlight** — highlights unhung words without adding them to the batch selection
 
<img width="967" height="318" alt="image" src="https://github.com/user-attachments/assets/14273b89-ce37-42d2-8607-91e421755b79" />

<img width="284" height="60" alt="image" src="https://github.com/user-attachments/assets/abf3c378-2e53-4d41-bc55-ef6964dadb9b" />

 
### 6.5 Tool Panel: Morph
 
Annotate the morphology of individual words.
 
1. Click the **Morph** tab
2. Click a word token — the panel populates; for Greek and Latin, Morpheus is queried automatically
3. Adjust the **Part of Speech** dropdown and any attribute dropdowns (case, number, gender, tense, mood, voice, degree)
4. Confirm to apply
 
**Cog icon options:**
- **Preselect** — automatically assigns every word in the sentence the first morphology candidate from the configured service
- **Alternate Morph** — allows entry of an alternative morphology microservice URL
 
<img width="966" height="1276" alt="image" src="https://github.com/user-attachments/assets/e106ef5b-90f8-440f-91be-8f2a64773238" />

<img width="916" height="501" alt="image" src="https://github.com/user-attachments/assets/c35ba9cb-09b8-4a2e-b76c-722ae9530cdd" />

 
### 6.6 Tool Panel: Relation
 
Assign dependency relation labels between words.
 
1. Click the **Relation** tab
2. Click the **child** word — it is highlighted
3. A relation label menu appears; select the label — the arc and label update immediately above the word in the sentence strip
 
**Cog icon options:**
- **Advanced Mode** — when multiple words are selected via the Selector or multiple select (ctrl+click), an option appears to assign all selected words the same relation at once
 
<img width="982" height="453" alt="image" src="https://github.com/user-attachments/assets/9c42ce67-44b1-4bea-9afa-6a3c539f6cbe" />
 
### 6.7 Tool Panel: aT (Artificial Token)
 
Add a word to the tree that does not appear in the original text (e.g. an implied verb).
 
1. Click the **aT** tab
2. Enter the word to be added
3. Select the **Insertion Point** (where in the word sequence the token should appear)
4. Click **Add token**
 
<img width="964" height="901" alt="image" src="https://github.com/user-attachments/assets/4b71326c-03d1-481c-aa63-6d3d6b2afb01" />
 
### 6.8 Tool Panel: Selector
 
Search for and batch-select tokens across the sentence.
 
1. Click the **Selector** tab
2. Enter a *token*, *form*, or *label* to search by
3. Matching words are highlighted; click individual words to deselect them from the batch
 
<img width="972" height="811" alt="image" src="https://github.com/user-attachments/assets/d5e9e694-7bfa-4308-a26c-b1e19db018ab" />
 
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
 
<img width="981" height="843" alt="image" src="https://github.com/user-attachments/assets/09816b95-f183-4927-9782-5e96bf56ab4b" />
 
### 6.10 Tool Panel: XML
 
View and directly edit the raw ALDT XML for the current sentence.
 
1. Click the **XML** tab
2. Click **Edit XML**
3. Make changes in the text area
4. Click **Confirm** — the XML is validated against the schema before being applied
 
<img width="972" height="788" alt="image" src="https://github.com/user-attachments/assets/6a29d4cd-ba92-46d6-a404-a27572158536" />
 
### 6.11 Autosave and Manual Save
 
- Every structural edit is automatically serialized back to XML and written to `localStorage` — no manual action needed during a session
- The **Save** button triggers a file download of the full treebank as `.xml`
- On **Exit**, `localStorage` is cleared — download before exiting to keep your work

### 6.12 Hot Keys
 
| Key | Action |
|---|---|
| `Esc` | Deselect all currently selected word tokens |
| `W` | Move the active selection one word forward in the sentence |
| `E` | Move the active selection one word backward in the sentence |
| `Right-click` (tree node) | Opens a quick-edit menu to reassign the word's dependency relation without switching to the Relation tab |

---