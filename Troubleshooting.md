If you are having problems, this page is for you.

Make sure that you check all of this.

- Did you type the command correctly? Are you using the wrong command?
- Is there an error message? If so, read it, and [ask for support](https://github.com/thetechrobo/support) (or, of course, fix it and create a PR).
  - If there is no error message, chances are that if you are using v.0.9-stable or later, or the latest commit on the `master` branch, it was logged in the file `palc.log`. You will have to go to the bottom of the file to find the message, and the format is something like this: `LEVEL @ DATE HOUR:MINUTE:SECOND Message (details). Logged on line xx in function FUNCTION, file FILENAME.`. `LEVEL` can be one of the following: `DEBUG` `INFO` `WARNING` `ERROR` `CRITICAL`. If `basicfunc.py` cannot be imported, it will log something like this: `CRITICAL @ 08/06/2020 10:01:14 Could Not Access basicfunc.py (No module named 'basicfunc'). Logged on line 51 in function <module>, file palc.py.`
- Are you on a prerelease? Are there any known bugs?
- Can you figure out what the problem is? If so, fork the repository, fix the problem, and fire up a PR.
- Is the download corrupt? Did you change the file?

If, after all this, you still can't figure it out, [ask for support here](https://github.com/thetechrobo/support). (Do not file an issue for bugs until they are known bugs.)