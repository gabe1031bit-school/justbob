<img src="https://cdn.hackclub.com/01a20a79-4864-7aa3-b7d4-b5c468d4a73a/unnamed.png" style="width: 250px; height: 250px;">

# justbob
heyo! this is just bob, a little buddy that grows with how long you have stayed in the tab. there are many upgrades you can give bob, and for every minute you stay with bob, he grows. with images to simulate every age. bob lives as long as you live. enjoy!

--

## installation guide :)

make sure you also have node.js before starting!!

### 1 Clone the repository.
Type in this command: `git clone https://github.com/gabe1031bit-school/justbob` into your OS's native terminal.

### 2 Navigate to the folder to where it cloned into.
Type in this command: `cd justbob` for any operating system.

### 3 Install Firebase CLI.
_But first..._ make sure you have a Firebase/Google account. To check, try to login to firebase. Follow all the steps they give you.

To install the Firebase CLI, type in this command `npm install -g firebase-tools` into your OS's native terminal.

### 4 Login into Firebase!

To login, use this command, `firebase login`.

### 5 Initialize the folder for Firebase.

To initialize the folder for Firebase, use this command `firebase init`.

Make sure to choose `Hosting`, then `Create A New Project` (_name it justbob-gvhc-[whatever you want after this]_), then `.`, then `n` to the rest of the questions.

### 6 Deploy!

To deploy, just use the command `firebase deploy`. That's it. Enjoy **Just Bob**!

--

## install using npm (locally. thanks reviewer.)

### 1 Clone the repository.
Type in this command: `git clone https://github.com/gabe1031bit-school/justbob` into your OS's native terminal.

### 2 Navigate to the folder to where it cloned into.
Type in this command: `cd justbob` for any operating system.

### 3 Initialize NPM.
Type in this command `npm init -y`. This will create a `package.json`.

### 4 Install VITE, if you haven't already...
Type in this command. `npm install -D vite`.

### 5 Configure NPM.
Use this command `npm pkg set scripts.dev="vite"`.

### 6 Start JUSTBOB!

Use this command. `npm run dev`. You will see `VITE ready Local: http://localhost:5173/` or a different port, if it is successful.
That's it. Enjoy my project.


## background info :)

just bob... i have no words to say other than really, really hard to keep alive. he was about medium hardness to code, it's a bit janky, but i'm planning to _not_ fix it. it's good for me, and it gives off a really good vibe. the most difficult part of coding justbob is the wait mechanism and how to implement `while (true)` without it completely breaking your browser!! the second most hardest thing is coding the hunger, the happy, and the sad timers... like look at this!!

    let bobState = 1;

    startBob();
    await wait(2000);
    bobNormal();
    while(true) {
        if (bobState === 1) {
            await wait(50000);
            bobSad();
        } else if (bobState === -1){
            bobNormal();
            await wait(100)
        } else {
            bobHungry(); 
        }
        await wait(11000)

        
    }

a monstrosity, ish. i tried my best with this project and I really, **_really_** hope you enjoy this project. thank you SO much for reading, it makes my day :P.

## a note to the reviewer :P

thank you for the awesome feedback all the time!! keep it coming! (if it actually needs fixes) i really hope you have a great day. :)

