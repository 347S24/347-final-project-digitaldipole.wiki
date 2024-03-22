### What's mailpit?
Good question. [Let them explain it?](https://mailpit.axllent.org)

_Note_: Needs further configuring

Once you've followed the steps below and can see the page, you can test that it's (sort of) working with: 

`./mailpit sendmail < email.txt`

### What does this mean for me?
Nothing I guess, but if you want to test the mail server functionality, you'll need to get the binary into your clone and then follow these steps:

### Setup
- Get yer [binary](https://github.com/axllent/mailpit/releases) here
- extract and put into the root of your clone
- give yourself execute permissions on it: `chmod +x mailpit` 
- launch another terminal (`cmd`/`ctrl`+`\` is the shortcut in VSCode integrated terminal to split)
- start the pit: `./mailpit`
- check it out at http://127.0.0.1:8025/

<p align="center">
<img src="https://github.com/347S24/347-final-project-digitaldipole/assets/137964366/63f697cc-6674-4384-b208-6b0484fad4c7" width=750px alt="would ya look at that">
<p align="center"><a href="https://i.imgflip.com/1nvs4z.jpg">would ya look at that!</p>
</p>

### ...help?
- there's a mailpit `README.md` in `mailpit_files/` within the root
- also make sure your binary doesn't sneak past `.gitignore`


