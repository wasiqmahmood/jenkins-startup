# Jenkins Seekhne Wala Project

Yeh ek simple project hai Jenkins seekhne ke liye.

## Project ki Files:
- `index.html` - Simple website
- `test.js` - Testing ke liye
- `Jenkinsfile` - Jenkins pipeline
- `README.md` - Yeh instructions

## Jenkins Setup Steps:

### Step 1: Jenkins Install Karo
1. https://jenkins.io/download/ par jao
2. Apne operating system ke hisaab se download karo

### Step 2: Jenkins Configure Karo
1. Browser main `http://localhost:8080` open karo
2. Administrator password enter karo
3. Suggested plugins install karo

### Step 3: Pipeline Project Banao
1. Jenkins dashboard par "New Item" click karo
2. Naam do: "mera-pehla-pipeline"
3. "Pipeline" select karo
4. OK click karo

### Step 4: Pipeline Setup Karo
1. Pipeline section main jao
2. Definition: "Pipeline script from SCM" select karo
3. SCM: "Git" select karo  
4. Repository URL: apna Git repository URL do
5. Script Path: "Jenkinsfile" likho
6. Save karo

### Step 5: Pipeline Run Karo
1. "Build Now" click karo
2. Progress dekho - har stage ka color change hoga
3. Console Output par click karke details dekho

## Kya Seekhoge:
- Jenkins pipeline kaise banate hain
- Automated testing
- Deployment process
- Build monitoringy

