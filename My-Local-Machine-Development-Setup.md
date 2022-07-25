Here's how I set up my Windows 11 Machine to produce this repo.

1. Get Windows Subsystem for Linux activated on your machine

   https://docs.microsoft.com/en-us/windows/wsl/install

2. Install Ubuntu for WSL

   [https://ubuntu.com/wsl](https://ubuntu.com/wsl)

3. Install Visual Studio .code (following the instructions for getting it working on WSL)

   [https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)


***


From there on I've done everything in Ubuntu

1. Start Ubuntu 

2. Install Node.js into WSL

   [https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl](https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl)

3. Create a projects folder and move into it

   > mkdir projects

   > cd projects


4. Using Ubuntu I did an Automatic set up of a Typescript project in Next.js.

   [https://nextjs.org/docs](https://nextjs.org/docs)

   For example:

   > npx create-next-app@latest --typescript

   (you are prompted for project name etc...)

At this stage you should have a working next.js website up in a browser on your local machine.

Next I pushed it to [https://github.com/](https://github.com/).