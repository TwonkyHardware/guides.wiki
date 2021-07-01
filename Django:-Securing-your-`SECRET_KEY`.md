# How to keep `SECRET_KEY` secret

When you run `$ django-admin startproject`, Django creates a basic set of files to get you started with a project, including a file `PROJECT/PROJECT/settings.py`.  One of the configuration parameters in this file is a `SECRET_KEY` value that the framework uses for a few security tasks.  For example, the `{% csrf_token %}` that you must include in the template of every form to prevent cross-site forgery requests is (or is derived from) the `SECRET_KEY` of `settings.py`.

As the Django Docs reminds you in a couple of places, 

* [Reference: Settings](https://docs.djangoproject.com/en/3.1/ref/settings/#secret-key)
* [How-To: Deployment checklist](https://docs.djangoproject.com/en/3.1/howto/deployment/checklist/#secret-key
)
* [Topics: HTTP Sessions](https://docs.djangoproject.com/en/3.1/topics/http/sessions/#using-cookie-based-sessions)

it's important to keep the value of this parameter a secret.  That means you shouldn't commit it to your code's version control repository!  If you do, and you place your Django code in a publicly-available repo like GitHub or GitLab, an attacker can find your `SECRET_KEY` there and use it against you.  This is true even if you remove the `SECRET_KEY` before moving your project to GitHub -- since in almost all cases you'll push your Git history into the repository along with the current code, an attacker can review the commit history of `settings.py` to find it.

This gives us a rule to remember for starting a Django project:

**Remove your `SECRET_KEY` before you first commit `settings.py` to your version control system.**

The docs give you a couple of hints for how to do this, but they leave a more complete explanation for the new user to blogs and wikis like this.

## Where to hide your key: 'config file' vs. 'environment variable'
The first question to answer is, "Where should I hide `SECRET_KEY`?  A functioning Django app needs the parameters in `settings.py`, so you can't not commit the file forever.  This means you'll need to remove the value of `SECRET_KEY` to somewhere else, but where?

The problem of keeping things like passwords and cryptographic keys out of a public repo is a common one, and the typical solution is to move such parameters to a dedicated configuration file that is not committed to the repo.  Then, when the program is deployed from its repo to a production server, the deploying developer must make sure that this config file is placed in the expected location on the server via a different mechanism so that the rest of the program can read its parameters.

For the specific case of Django's `SECRET_KEY`, however, you'll find from various blog posts and Stack Overflow questions like [this one](https://stackoverflow.com/questions/15209978/where-to-store-secret-keys-django) that a popular alternative to the "config file" approach is to set `SECRET_KEY` as a shell environment variable on your production server.  At first glance, you might have a couple of objections to this notion, namely:

* Aren't environment variables accessible to any process running in the shell?  That seems like a bad place to put something I want to keep secret and that only the Django process needs to know.

* When I define an environment variable in a shell session, that variable disappears at the end of the session.  Won't I have to re-enter `SECRET_KEY` as an environment variable every time my cloud-based hosting provider spins up a new instance of my app?

These are good questions that are worth exploring.

### Environment variables: security
On the first, it's true that environment variables are typically accessible to all processes running in the same shell.  Thus, if an attacker manages to start a hostile process in the same environment as your Django app, they could in principle steal your `SECRET_KEY`.  The "config file" approach, by contrast, can use file ownership and permission settings to ensure that only the process that needs access to its contents is able to do so.  

In practice, this isn't a huge worry.  It's fairly hard for an average attacker to gain enough access to a system to run their own processes, and if they do, the entire system should be considered compromised and scrapped; the fact that you stored your `SECRET_KEY` in a permissions-protected config file wouldn't change that.  So, even though the "config file" approach is safe*est* (assuming you assign it least-access permissions), the "environment variable" approach is acceptably safe.

### Environment variables: persistence
On the second, it's true that environment variables are, in general, transient, and you wouldn't expect them to carry over from one shell to the next without some level of hassle on your part.  There are a few ways to make environment variables more persistent, however.  The standard UNIX solution to this problem is to place environment variables in a shell profile file, like `~/.bashrc` or `~/.bash_profile` that you may have seen in other contexts.  These files are read in by the shell process (in this case Bash) at startup, making their contents available in all shell sessions at all times.  For the specific case of setting Django's `SECRET_KEY` as a persistent environment variable, you'll see this approach suggested as well as similar strategy of placing of reading it into the environment from a dedicated file, often called `.env`, as in this Stack Overflow [answer](https://stackoverflow.com/a/61437799/7886407) which uses the Python package `dotenv` to manage `SECRET_KEY` as an environment variable.  These solutions, however, are just the "config file" approach with extra steps!  If we're weighing the two approaches, setting an environment variable via an external file doesn't offer much as a solution over a regular config file.

One more thing to consider, though, is that methods of setting environment variables and how persistent they are over the lifecycle of your application is highly dependent on your hosting provider.










