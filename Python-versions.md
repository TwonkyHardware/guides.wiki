# Python versions
## History
Python 2 was first released in 2000.  This version saw the language's most rapid growth in popularity yet, and many programs and libraries were written using it.  Eight years later, in 2008, Python 3 was released.  Python 3 was not backwards-compatible with Python 2; an interpreter created to handle Python 3 programs wouldn't generally be able to also process Python 2 programs.  Thus, the majority of program written under Python 2 would need to be manually updated to ensure compatibility with Python 3.

In order to give people time to update their Python 2 programs, Python continued to maintain both 2 and 3 versions of the language.  However, Python didn't immediately set a deadline for deprecating Python 2, so the majority of developers didn't prioritize converting their code base.  This state of affairs dragged on for so long that it became a self-sustaining cycle: Python continued to support Python 2, so programmers didn't bother updating their Python 2 code, so Python had to continue to support Python 2, so programmers didn't bother updating their code, and so on.  

Eventually, in 2014, Python declared once and for all that they would cease supporting Python 2 on January 1, 2020.  This gave everyone an additional 6-year window, in addition to the 6 years that had already passed since the release of Python 3, to finally update their Python 2 code to Python 3.

As of this writing (January 2020), Python 2 is finally, and at long last, officially at end-of-life.  Nevertheless, a great many programs and libraries still exist as Python 2.  These include open source libraries abandoned by their creators and never picked up by other developers, business code that businesses never put resources into updating, and all kinds of other code.  At this point, we'll have to wait and see what kinds of effects this body of unsupported code ends up having.

## What you need to know
### What version of Python should I use?

**Use Python 3.**

When starting new projects, start them in Python 3.

If you are just starting to learn Python, learn and use Python 3.  If you're using older resources to learn, make sure those resources are written for Python 3, not Python 2.

Unfortunately, the length of time that the Python 2/Python 3 bifurcation existed during Python's greatest rise in popularity means that we can't stop this guide at the statement **Use Python 3.**  The situation introduced some complexities that remain in the Python ecosystem even after the death of Python 2 that you need to be aware of.

### What version of Python **am** I using?

This question is, in practice, more important than the previous one.  The operating system that you use to write and execute Python programs was likely left in a confused state by the Python 2/3 issue.




## Resources
https://old.reddit.com/r/linux4noobs/comments/ekcagf/python_3_required/