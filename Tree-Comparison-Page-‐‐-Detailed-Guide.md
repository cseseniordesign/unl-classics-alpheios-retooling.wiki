## 7. Tree Comparison Page -- Detailed Guide
 
Accessed by uploading two XML files under **Advanced Options → Compare Two Treebanks** on the input page.
 
### 7.1 Loading Trees
Upload **Tree A** and **Tree B** XML files, then click **Compare**. Tree A appears on the left and acts as the reference; Tree B appears on the right and shows any inconsistencies relative to Tree A.
 
<img width="809%" height="345%" alt="image" src="https://github.com/user-attachments/assets/b4917fce-ac24-46b3-94d8-84f6a9d7439d" />
 
### 7.2 Navigating Sentences
 
Each tree has its own set of navigation controls (identical to the editor):
- ⏮ ◀ dropdown ▶ ⏭
- Trees can be navigated independently
 
<img width="1731%" height="56%" alt="image" src="https://github.com/user-attachments/assets/52d0e7c4-56b2-4f9d-b855-ed6846b3065e" />
 
### 7.3 Visual Diff
 
Words with differing head assignments or relation labels are highlighted in Tree B.

| Incorrect Type | Description |
| --- | --- |
| Relation | When highlighted, this indicates that relation of a word is incorrect |
| postag | When highlighted, this indicates that morphology of a word is incorrect |
| Connecting Line | When red, this indicates that the connected nodes do not belong as parent and child |
 
<img width="1000%" height="600%" alt="image" src="https://github.com/user-attachments/assets/915de603-f478-459e-a82f-30a103d6a625" />
 
### 7.4 Comparison Data Table
 
Click the **Table** button or scroll down below the trees to view the empirical
difference summary:
 
- Per-sentence statistics on matching vs. differing annotations
- All sentence numbers listed below the table
  - **Green** — sentence is a perfect match between Tree A and Tree B
  - **Red** — sentence has at least one inconsistency
  - Clicking a sentence number navigates both trees to that sentence
 
<img width="2047%" height="881%" alt="image" src="https://github.com/user-attachments/assets/5d4b9d3f-d185-4c8d-93a6-b8447b0417a2" />

<img width="1218%" height="309%" alt="image" src="https://github.com/user-attachments/assets/bb705d2d-7a18-4ba0-b1c3-e6688ef2a15f" />

 
---