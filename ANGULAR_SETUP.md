## Angular Setup with Comments (Step-by-Step)

1️⃣ Install Node.js

👉 Angular needs Node.js

       node -v
       npm -v
       
   Node.js is needed to build, run, and manage Angular projects.
   
   Without Node.js:
   ❌ You cannot use ng new, ng serve, ng build
   
 
2️⃣ Install Angular CLI (Global)

    ```npm install -g @angular/cli```

👉 CLI = tool to create and manage Angular projects.

		Check version:
		ng version


 
3️⃣ Create Angular Project

        ng new my-app

        my-app = project name

4️⃣ Go to Project Folder

        cd my-app

5️⃣ Run Angular Project

        ng serve

Open browser:

http://localhost:4200





## ng serve, ng build, and npm run start


1) ng serve – For Development (Local Run)


💡 What it does:

      Runs Angular app locally
      Starts a dev server
      Auto reload when code changes


2) ng build – For Production Build

Angular uses the TypeScript compiler (tsc) to convert TypeScript into JavaScript during the build process. Babel is not used by default in Angular, but it can be integrated optionally for additional JavaScript transformations.

💡 What it does:

      Compiles Angular app
      Optimizes code (minify, bundle)
      Creates dist/ folder
      Ready for deployment


3) npm run start – Run Script from package.json

💡 What it does:

      Runs a script defined in package.json

        Example package.json:

        "scripts": {
        "start": "ng serve",
        "build": "ng build"
        }