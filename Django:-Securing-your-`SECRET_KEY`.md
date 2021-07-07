# How to keep `SECRET_KEY` secret

When you run `$ django-admin startproject`, Django creates a basic set of files to get you started with a project, including a file `PROJECT/PROJECT/settings.py`.  One of the configuration parameters in this file is a `SECRET_KEY` value that the framework uses for a few security tasks.  For example, the `{% csrf_token %}` that you must include in the template of every form to prevent cross-site forgery requests is (or is derived from) the `SECRET_KEY` of `settings.py`.

As the Django Docs reminds you in a couple of places, 

* [Reference: Settings](https://docs.djangoproject.com/en/3.1/ref/settings/#secret-key)
* [How-To: Deployment checklist](https://docs.djangoproject.com/en/3.1/howto/deployment/checklist/#secret-key
)
* [Topics: HTTP Sessions](https://docs.djangoproject.com/en/3.1/topics/http/sessions/#using-cookie-based-sessions)

it's important to keep the value of this parameter a secret.  That means you shouldn't commit it to your version control system with the rest of your code!  If you do, and you make your source code publicly-available as in a GitHub or GitLab repo, an attacker can find your `SECRET_KEY` there and use it to compromise your site.  This is true even if you remove the `SECRET_KEY` before moving your project to GitHub -- since in almost all cases you'll push your Git history into the repository along with the current code, an attacker can review the commit history of `settings.py` to find it.

This gives us a rule to remember for starting a Django project:

**Remove your `SECRET_KEY` before you first commit `settings.py` to your version control system.**

The docs give you a couple of hints for how to do this, but they leave a more complete explanation for the new user to blogs and wikis like this.  And if you didn't do this, don't panic.  It's not a huge deal, see "So you did it anyway" below.

## Where to hide your key: 'config file' vs. 'environment variable'
The first question to answer is, "Where should I hide `SECRET_KEY`?  A functioning Django app needs access to the various parameters in `settings.py`, so you can't not commit the file forever.  This means you'll need to remove the value of `SECRET_KEY` to somewhere else, but where?

The problem of keeping things like passwords and cryptographic keys out of a public repo is a common one, and the typical solution is to move such parameters to a dedicated configuration file that is not committed to the repo.  Then, when the program is deployed to a production server, the deploying developer must separately make sure that this config file is placed in the expected location on the server so that the rest of the program can access its contents.

For the specific case of Django's `SECRET_KEY`, however, you'll find from various blog posts and Stack Overflow questions like [this one](https://stackoverflow.com/questions/15209978/where-to-store-secret-keys-django) that a popular alternative to the "config file" approach is to set `SECRET_KEY` as a shell environment variable on your production server.  At first glance, you might have a couple of objections to this notion, namely:

* Aren't environment variables accessible to any process running in the shell?  That seems like a bad place to put something I want to keep secret and that only the Django process needs to know.

* When I define an environment variable in a shell session, that variable disappears at the end of the session.  Won't I have to re-enter `SECRET_KEY` as an environment variable every time my cloud-based hosting provider spins up a new instance of my app?

These are good questions that are worth exploring.

### Environment variables: security
On the first, it's true that environment variables are typically accessible to all processes running in the same shell.  Thus, if an attacker manages to start a hostile process in the same environment as your Django app, they could in principle steal your `SECRET_KEY`.  The "config file" approach, by contrast, can use file ownership and permission settings to ensure that only the process that needs access to its contents is able to do so.  

In practice, this isn't a huge worry.  It's fairly hard for an average attacker to gain enough access to a system to run their own processes, and if they do, the entire system should be considered compromised and scrapped; the fact that you stored your `SECRET_KEY` in a permissions-protected config file wouldn't change that.  So, even though the "config file" approach is safe*est* (assuming you assign it least-access permissions), the "environment variable" approach is acceptably safe.

### Environment variables: persistence
On the second, it's true that environment variables are, in general, transient, and you wouldn't expect them to carry over from one shell to the next without some level of hassle on your part.  There are a few ways to make environment variables more persistent, however.  The standard UNIX solution to this problem is to place environment variables in a shell profile file, like `~/.bashrc` or `~/.bash_profile` that you may have seen in other contexts.  These files are read in by the shell process (in this case Bash) at startup, making their contents available in all shell sessions at all times.

For the specific case of setting Django's `SECRET_KEY` as a persistent environment variable, you'll see this approach suggested as well as similar strategy of reading it into the environment from a dedicated file, often called `.env`, as in this Stack Overflow [answer](https://stackoverflow.com/a/61437799/7886407) which uses the Python package `dotenv` to manage `SECRET_KEY` as an environment variable.  These solutions, however, are just the "config file" approach with extra steps!  If we're weighing the two approaches, setting an environment variable via an external file doesn't offer much as a solution over a regular config file.

A bigger consideration than this, though, is that the treatment of environment variables in your production platform can vary greatly from one hosting provider to another.  Heroku, for example, a popular hosting provider for Django webapps, allows you to set environment variables as what they call ["config vars"](https://devcenter.heroku.com/articles/config-vars) which they keep constant across shell sessions so that you only have to set `SECRET_KEY` (for example) when you first deploy your app.  Heroku, in fact, requires you to use this approach over the "config file" approach, since your app must fully deploy from Git -- the platform doesn't give you a means to upload a config file separately from your repo.

### tl;dr: Allow for both
What we can conclude from these various points is this:
* We should somewhat prefer the "config file" approach because of its slightly better security and guaranteed persistence, but
* The "environment variable" approach is also acceptable, and we might even have to use it on some hosting providers.

The most flexible strategy, then, is to be prepared for either.  If we can, we'll store `SECRET_KEY` in an external config file; if we can't do that, we'll set it as an environment variable.

## Implementation

Find the section of your `PROJECT/PROJECT/settings.py` file that contains the `SECRET_KEY` parameter, it should look something like this:
```
# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'b&1&vp@%8o0l&l7p$2z4^q0u$hcaw07*!sa2%6d%lvwsw4bcnj'
```

Add the following code to 1) check for an external file containing `SECRET_KEY` or, failing that, 2) look for `SECRET_KEY` as an environment variable:
```
keyfile = './PROJECT/sec_key.txt'
if os.path.isfile(keyfile):
    with open(keyfile) as f:
        SECRET_KEY = f.read().strip()
elif "SEC_KEY" in os.environ:
    SECRET_KEY = os.environ("SEC_KEY")
else:
    raise Exception("Secret key not found")
```
There's a few things to note here.
* I've chosen to call my config file `sec_key.txt` and my environment variable (or Heroku config var) `SEC_KEY`, but you can call yours whatever you want.
* Even though this code is in `PROJECT/PROJECT/settings.py`, **the location of the config file should be given with respect to `PROJECT/manage.py`**, since that's the file that imports and executes `settings.py` at runtime.
* Obviously, replace `PROJECT/` and `PROJECT/PROJECT/` with whatever is appropriate for your Django directory names.
* `settings.py` already imports the `os` package, so `os.path.isfile()` and `os.environ()` are available to us with no additional work.
* I should probably make the Exception in the final `else` clause more specific, but I haven't gotten around to that yet.

Speaking of the final `else` clause:  Many examples of reading `SECRET_KEY` from an external source will have an explicit secret key value there to use as a default, as in
```
if os.path.isfile(keyfile):
    with open(keyfile) as f:
        SECRET_KEY = f.read().strip()
elif "SEC_KEY" in os.environ:
    SECRET_KEY = os.environ("SEC_KEY")
else:
    # Not recommended:
    SECRET_KEY = 'b&1&vp@%8o0l&l7p$2z4^q0u$hcaw07*!sa2%6d%lvwsw4bcnj'
```
The thinking here is that in the production environment, either the config file or environment variable will be found, so if the `else` clause is reached it's safe to assume we're in a development environment and can use a development-only `SECRET_KEY`.  Presumably the config file or environment variable `SECRET_KEY` would be set to something different in production, so having this "development default" included in `settings.py` is safe to commit to your repo.

**I recommend against this**.  Here's why.  In the above case, the default to the development key is silent, so that if you have your config file in the wrong place and/or have set your environment variable incorrectly, then your application will end up using the default key -- that is, the one committed to your repo -- without you realizing it.  It's better to break with an exception in that event, so that you can fix the error and be certain that Django is using a key that isn't publicly accessible.

With the above code in place, all that remains is to create the `sec_key.txt` file and copy the value of `SECRET_KEY` into it.  Just copy the **value itself**; that is, from `settings.py`,
```
SECRET_KEY = '{Just copy this part, excluding the single quotes}'
```
so that the contents of the file `sec_key.txt` are, for example,
```
b&1&vp@%8o0l&l7p$2z4^q0u$hcaw07*!sa2%6d%lvwsw4bcnj
```

Now add `sec_key.txt` to your `.gitignore` file, and delete the `SECRET_KEY` line entirely from `settings.py` before the first time you commit `settings.py` to your repo.  Don't worry, it's safe to delete; if you screw something up and lose it, you can always generate a new one (see below).

Even if you know your production system will use the "environment variable" approach (say, if you plan to use Heroku), it's still good to have `SECRET_KEY` contained in a separate config file, since when you set your environment variable, you'll need to copy and paste it from somewhere.  That "somewhere" is now `sec_key.txt` (or whatever you named it), which is safely kept out of your repo by `.gitignore`.

## So you did it anyway
Most developers will make the first commit of their source code early in the development process, especially when using a system like Django that automatically generates a substantial set of code for you that you'll want to track from the beginning.  Given that the Django docs don't exactly go out of their way to warn you about including `SECRET_KEY` in your first commit before it's too late, there's an excellent chance you've already committed it with `settings.py` before you discover that you weren't supposed to do that.

Don't worry!  This is an easily fixable mistake.  When following the above guide for moving `SECRET_KEY` into a config file or an environment variable, all you'll need to do is generate a new `SECRET_KEY` instead of copying the original one that was created with `settings.py`.

### Generating a new `SECRET_KEY`
In principle, `SECRET_KEY` can be set to anything.  It's a standalone value, meaning it doesn't need to be matched to anything else in your Django project, and you can change it at will.

Nevertheless, for cryptographic security, it's best to have a `SECRET_KEY` that's difficult to guess, and the best way to acheive that is to use the same key generation function that Django does, and that function is `django.core.management.utils.get_random_secret_key()`.

You can use this function from the Python interpreter, as shown:
```
$ python3
Python 3.6.9 (default, Nov  7 2019, 10:44:02) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from django.core.management.utils import get_random_secret_key
>>> print(get_random_secret_key())
{new secret key output}
```
to print out a new key you can copy & paste into your config file (this example is from a Ubuntu 18.04 system; it's possible that on your system the Python 3 shell interpreter is `python` instead of `python3`.  Adjust as needed).

Depending on how you have your Python environments set up, it's possible that the system-wide Python shell interpreter doesn't know where to find the Django-specific package `django.core.management.utils`.  If that's the case for your system, you may instead need to use Django's own built-in Python shell, invoked with `$ python3 manage.py shell` or something similar (again, `python3` / `python` depending on what your system uses, and `manage.py` is given with respect to your current working directory).  Be aware the Django shell won't open if you don't have a valid `SECRET_KEY` set, so if you need to generate a new `SECRET_KEY` using this method, get the new one **before** deleting the old one!  (And if you already deleted the old one, use any string at all for `SECRET_KEY` just long enough to start the Django shell and get a new, cryptographically secure one.)
