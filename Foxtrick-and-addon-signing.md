# Foxtrick leaves *AMO*

**Foxtrick** add-on was removed from [addons.mozilla.org](https://addons.mozilla.org) platform, herein called **AMO**. Have no fear, you can still download *Foxtrick* from our website at [foxtrick.org](https://www.foxtrick.org/download).

This decision was made in light of recent [Mozilla policy changes](https://blog.mozilla.org/addons/2015/02/10/extension-signing-safer-experience/). Detailed description follows.

## What is the problem, exactly?
Simply put, *AMO* is unreliable. The current stable *Foxtrick* version is `0.15.2` while the last approved version on *AMO* was `0.13.0.1.1` which is unsupported and practically broken.

*AMO* staff need to review all add-on versions before they approve them. The difference in version number is mainly caused by two factors:

1. *AMO* review guidelines are too strict;
2. *AMO* reviews are too slow.

### Strict review guidelines
This does not mean that *Foxtrick* is unsafe or actively trying to compromise you. The reality of it is *AMO* reviewers use automated code analysis tools that are too 'dumb' for such a complex multi-browser add-on as *Foxtrick*.

They are essentially only doing text analysis and flag a lot of false-positives in our code. After careful manual analysis *Foxtrick* has been admitted to *AMO* on numerous occasions. The problem is not all reviewers put in the same effort to analyse our code. Furthermore, they do not have the tools to mark those false-positives causing the same 'problems' to be flagged time and again which leads to the same discussions and, eventually, frustration.

### AMO reviews take an unreasonable amount of time
Problem #1 is vastly compounded by the shear amount of time it takes to review a single version. 

It has never taken *AMO* reviewers less than **two months** to review *Foxtrick*. Most of reviewers are volunteers and they are actively avoiding our add-on for as long as possible due to its complexity and size. What is more, if an add-on is rejected for the slightest problem, the countdown starts from zero, even if you only need to make a small fix.

A lot of things can happen in Hattrick in two months and Mozilla never cease to make their own changes to add-on architecture either.

## Why act now?

> **Version 0.15.1.1** <br/>
> Submitted on *April 20, 2015* <br/>
> Queue Position: 56 of 346 <br/>

As you can see, we've been waiting for 16 weeks this time and the queue position barely moved during the last 14 weeks. Notice that this is not even the latest version and the one before that did not make it in time either. Keep in mind that queue position is reset each time you upload a new version. This is simply unmanageable.

## What happened?
*Mozilla* is on its way to [introducing add-on signing](https://blog.mozilla.org/addons/2015/02/10/extension-signing-safer-experience/). 

ALL *Firefox* add-ons will soon be disabled unless they are digitally signed. Signing requires uploading your add-on to *AMO*. It appears the increased volume of add-on submissions ground the review process to a halt.

Not everybody wants to have their add-ons publicly available, thus *Mozilla* has recently added a new option: *unlisted* add-ons. They have less strict review guidelines and extremely short queues, for now. This system is what *Foxtrick* will now be using.

Disabling* add-ons without a digital signature will start with ***Firefox* version 41** which will soon enter *beta* stage. However, this deadline seems to be more for *Mozilla* (they have not finished preparing for it yet) than add-on developers who do not really have much of a choice or say in it. There has been a lot of [outcry from developers](https://groups.google.com/forum/#!forum/mozilla.addons.user-experience) but that has not changed much so expect a lot of advanced add-ons to soon be broken.

\* **NB:** It will still be possible to install unsigned add-ons by using unstable or special Firefox versions. See [Signing FAQ](https://wiki.mozilla.org/Addons/Extension_Signing) for details.

## Why unlist?

Aside from the problems with being listed on *AMO* that have already been detailed there is another major one: an add-on cannot both be listed and unlisted at the same time. This creates a problem for users who downloaded our add-on from [Foxtrick website](https://www.foxtrick.org/download).

There are about `25,000` *Firefox* users who downloaded *Foxtrick* from `foxtrick.org` and only about `15,000` users that are still on an old version from *AMO*. Since an add-on cannot be both listed and unlisted at once, an add-on ID change is necessary if we would continue staying on *AMO*.

### Our options
**A)** Stay on *AMO* and change our add-on ID for `foxtrick.org` downloads. This means all users from `foxtrick.org` would be forced to download next *Foxtrick* update manually due to a different ID. Those using *AMO* though would still need to wait who knows how long for updates, if even accepted.

**B)** Stay on *AMO* and change our add-on ID for *AMO* downloads. This means unlisting our current add-on ID and creating a new ID for *AMO* submissions. I am afraid those `15,000` users would still not upgrade to a new Foxtrick version. Furthermore, our queue position and review history (if any) would be reset.

**C)** Unlist *Foxtrick* and leave *AMO* altogether. Those `15,000` users would need to find where to download *Foxtrick* by themselves.

*AMO* users are in a bad situation either way and **option A** was entirely unsatisfactory. After some debate between developers we decided to choose **option C**.

## TL;DR. What does this mean for me exactly?
Nothing much. You will not be able to use *Foxtrick* downloaded from [addons.mozilla.org](https://addons.mozilla.org) any more. All users are encouraged to download the latest version from the [Foxtrick website](https://www.foxtrick.org/download). We plan to release a digitally signed compatibility update soon.
