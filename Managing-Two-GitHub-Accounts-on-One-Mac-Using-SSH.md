📘 User Manual

# Managing Two GitHub Accounts on One Mac Using SSH

📌 Objective

To configure and manage two GitHub accounts on the same Mac without deleting or affecting either account.

**Accounts configured:**

* Old Account: aashishbhagwat4u@gmail.com
* New Account: contact@creativehand.co.in

**🧱 Overview of Solution**

We used:

* Separate SSH keys
* SSH configuration aliases
* Per-project Git identity setup

**This allows:**

* Cloning repositories from different accounts
* Pushing commits to correct GitHub profiles
* No account conflicts
* No credential switching required

***

**1. Step 1 — Generate SSH Keys**

* For Old Account - `ssh-keygen -t ed25519 -C "aashishbhagwat4u@gmail.com"`
* When prompted for filename: `/Users/aashishbhagwat/.ssh/id_ed25519_old`
* For New Account - `ssh-keygen -t ed25519 -C "contact@creativehand.co.in"`
* When prompted for filename: `/Users/aashishbhagwat/.ssh/id_ed25519_new`

**2. Step 2 — Add Keys to SSH Agent**

`eval "$(ssh-agent -s)"`
`ssh-add ~/.ssh/id_ed25519_old`
`ssh-add ~/.ssh/id_ed25519_new`

**3. Step 3 — Add Public Keys to GitHub**

* Copy public keys: `cat ~/.ssh/id_ed25519_old.pub`
* Add this key to: GitHub (Old Account) → Settings → SSH and GPG Keys
* `cat ~/.ssh/id_ed25519_new.pub`
* Add this key to: GitHub (New Account) → Settings → SSH and GPG Keys

**4. Step 4 — Configure SSH Aliases**

* Edit SSH config file: `nano ~/.ssh/config`
* Add:

`# Old GitHub Account`
`Host aashishb4u`
  `HostName github.com`
  `User git`
  `IdentityFile ~/.ssh/id_ed25519_old`

`# New GitHub Account`
`Host creativehand`
  `HostName github.com`
  `User git`
  `IdentityFile ~/.ssh/id_ed25519_new`
* Save and exit.

**5. Step 5 — Test Authentication**

* Test Old Account: `ssh -T git@aashishb4u`
* Test New Account: `ssh -T git@creativehand`
* Expected output:

`Hi <username>! You've successfully authenticated...`

* Each test should show a different GitHub username.

**6. Step 6 — Clone Repository Using Correct Account**

* Clone Using Old Account: 
`git clone git@aashishb4u:username/repository.git`

* Clone Using New Account
- Example:

* Repository: `https://github.com/Covision-Consultants/covision-global-view-eval.git`
* Clone command: `git clone git@creativehand:Covision-Consultants/covision-global-view-eval.git`

7. Step 7 — Set Git Identity Per Project (Important)

**8. After cloning:**

* For Old Account Projects
`git config user.name "Aashish Bhagwat"`
`git config user.email "aashishbhagwat4u@gmail.com"`

* For New Account Projects
`git config user.name "CreativeHand"`
`git config user.email "contact@creativehand.co.in"`


This ensures commits are linked to the correct GitHub profile.