### Angular:

In order to run an Angular application, you need the following prerequisites to be installed,

&nbsp;&nbsp;_a.  Node.js_

&nbsp;&nbsp;_b. Angular CLI_

#### &nbsp;&nbsp;_a. Node.js_

Angular requires Node.js version 10.9.0.

To check your version, run node -v in a terminal/console window.

To get Node.js, go to nodejs.org 

npm package manager

Angular, the Angular CLI, and Angular apps depend on features and functionality provided by libraries that are available as npm packages. To download and install npm packages, you must have an npm package manager.

This setup guide uses the npm client command line interface, which is installed with Node.js by default.

To check that you have the npm client installed, run npm -v in a terminal/console window.

#### &nbsp;&nbsp;_b. Angular CLI_

we use the Angular CLI to create projects, generate application and library code, and perform a variety of ongoing development tasks etc.

To install the Angular CLI using npm, open a terminal/console window and enter the following command:

     npm install -g @angular/cli

#### Once the initial setup is done :

      Clone from the Git repository.
      Change the working directory to the respective UI folder.
      Run the following command to install the dependant libraries/packages .
         npm i or npm install
      Start Angular app by using the ng serve command.

#### For example,
     
     1. Clone the git repository to your local by running the command in your terminal/console.

           git clone https://github.com/mosip/mosip-ref-impl.git

     2. Change to the respective UI directory by entering the command in terminal/console.

         ex. cd pre-registration-ui.

     3. Once your into the your UI directory folder run the command .
      
         npm i or npm install
    
     4. After installing the packages , you are ready to start the app , to start run the command .

         ng serve
      
     Once the below message is shown in the console/terminal you have successfully started the application .   


    ** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **