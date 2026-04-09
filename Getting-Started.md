## 3. Getting Started
 
### 3.1 Prerequisites
- A modern browser with ES Module support — Chrome or Edge recommended
  - Firefox and Safari have known issues with downloading XML smoothly
- A local file storage system (for saving downloaded XML files)
 
### 3.2 Installation
```bash
git clone https://github.com/unl-classics/alpheios-retooling.git
cd unl-classics-alpheios-retooling
npm install
```
No build step is required. `npm install` only fetches Jest and the `xmllint-wasm`
runtime dependency.
 
### 3.3 Running the App
 
**Option A — GitHub Pages (recommended)**
Open the hosted version directly:
`https://cseseniordesign.github.io/unl-classics-alpheios-retooling/`
 
**Option B — Local server**
ES Modules require a server; opening `index.html` directly as a file will not work.
 
```bash
npx serve .
# then open http://localhost:3000
```
 
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```
 
---