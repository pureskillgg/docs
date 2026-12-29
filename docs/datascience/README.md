---
description: Free, tick-level Counter-Strike 2 match data for research and development, what the data set holds, how to get it, and how to read it.
---

# PureSkill.gg Data Science

## FAQ

### What data is available?

The [PureSkill.gg Competitive Gameplay Data Set] contains
Counter-Strike 2 (CS2) match data from matchmaking, FACEIT, and other
third-parties.
Contains full player telemetry and timestamped game events.
New matches are added every day. Each match is one zip of 58 files: 57 channel
files plus an index object. Older matches hold fewer channels; the
[archive](/datascience/old/#what-older-revisions-hold) says what each day holds.

The data set carried Counter-Strike: Global Offensive (CS:GO) data until CS2
replaced the game in 2023. Of those matches, only two days from
December 2021 are still offered, [on Google Drive](/datascience/adx/cs2/csds/getting-the-data#on-google-drive). The
[archive](./old/) keeps the pages that described them.

### How can I get started?

Start with the [Quickstart]: it takes you from approved access to a
query over a day of matches, in Python. [Getting the Data] explains how the
data is delivered and laid out.

[The tutorial][tutorial] is a longer course and a project skeleton you can
build on. It was written for older data, and parts of it don't work with the
data published now.

### Why are you doing this?

We want to see the amazing stuff you'll do with it!
Working with AI researchers using Counter-Strike to solve really hard problems inspired us to
contribute back and open this up to anyone.

We hope this work can fuel everything from one's first data science experience, to their
next hackathon, school project, all the way to groundbreaking research.

### Who can use the data?

Anyone with a use case that adheres to the license.

The data is licensed under [CC BY-NC-SA 4.0], which means you
may not use the data for commercial purposes, you must attribute PureSkill.gg,
and you must use the same license for any derived work.

### Does it cost money?

The data set is released for free, however, the process
of downloading the data will incur standard AWS fees
for using the cloud provider's bandwidth.

See the [Cost FAQ](#cost-faq) for details.

### How long is the data kept?

About two years. After that, a match moves to an archive that can't be downloaded
from. The data starts on 2026-10-09: earlier matches were delivered through AWS
Data Exchange, and only two small sets [on Google Drive](/datascience/adx/cs2/csds/getting-the-data#on-google-drive) are still offered.

If you need a particular stretch of time, download it rather than assuming it
will still be there. If you have a good reason to need an older match,
[contact us][email] and we may be able to restore it.

### Why do I need to ask for access?

We want to know what the data is used for, and we turn down anything that could
help someone cheat. [Asking for access][access] also means agreeing not to try to
identify anyone in the data. Access is always free.

### Is the data set still on AWS Data Exchange?

No. AWS is closing Data Exchange down, so in December 2026 the data set moved to an
Amazon S3 bucket of our own. If you were subscribed, your AWS account already has
access: see [Getting the Data].

### Are you selling my data?

Absolutely not!
The data set is free and for the community.
We hope the data will be used for cool stuff,
and for future improvements to Coach!

### Does this mean everyone will know how n00b I am?

Nope! Not from here at least.
Before a match is published, we remove or replace names, Steam IDs, chat and
the other values listed on [PII Removal][pii removal], using
[open source tooling][anonymization].

### Can I opt-out?

Currently we do not provide a way for users of PureSkill.gg to opt-out
of inclusion in the data set.
You may, however, ask for your account to be deleted,
which will stop inclusion of future matches.

Please note that even though your match data is
in the data set, it carries **no name or account id** of yours.

### I have more questions?

That wasn't a question.
But it's ok, you can ask in the Dojo channel on [Discord].
We want to help you and get your feedback!

## Technical FAQ

### What are the developer tools?

- **[PySkill][makenew-pyskill]:**
  Project skeleton for doing PureSkill.gg data science with Python.
  It is also the tutorial.
- **[Data Science Developer Kit (DSDK)][dsdk]:**
  Python library for working with the data.
  Read csds, create tomes, and more.
- **[CS:GO Data Science Developer Kit (CSGO DSDK)][csgo-dsdk]:**
  Python library with tools specific to Counter-Strike data science.
  The name predates CS2; it is the right library for CS2 data.
- **[PureSkill.gg Data Science Showcase][datascience-showcase]:**
  Demonstrations and examples of neat applications of PureSkill.gg data.
- **[PureSkill.gg Docs][docs]:**
  This website.

### Are the developer tools stable?

Mostly.
We don't anticipate major changes before releasing version 1 of our libraries.
Please report any issues on GitHub.

Libraries follow the principles of [semver].
Beta releases may see breaking API changes before their final release, while release candidates
will avoid this unless absolutely necessary.

Python projects use the [PEP 440] standard version format
of `1.2.3` for stable releases, `1.2.3b0` for beta releases,
and `1.2.3rc0` for release candidates.
This is a small cosmetic difference, but otherwise, the semantic meaning will follow [semver].

### What do I need to use the developer tools?

The minimum [tutorial requirements] are [Python] and [uv].

### Which version of Python do I need?

The tutorial skeleton requires **Python 3.14 or newer**.
The libraries themselves, `dsdk` and `csgo-dsdk`, support 3.11 and newer, so you
can use them from an older project if you need to.

To install an isolated Python version, [uv] can do it for you with
`uv python install`. [pyenv] for Linux and Mac, or [pyenv-win] for Windows,
also work.

### Why do I need to use uv to install dependencies?

uv guarantees each project runs in an isolated environment with pinned dependencies.
This is the only way to ensure reproducible tests and builds.
Earlier versions of the tutorial used [Poetry]; the projects moved to uv and the
lock files are no longer compatible.

You can try to use an alternative Python package manager,
but we cannot offer support.

### Can I use my favorite editor or IDE?

Yes.
If your editor or IDE integrates with Python,
ensure you refer to its documentation for using it with Python virtual environments.

### Can I contribute?

Yes! Please use [Discord] or GitHub issues.
We will consider additional forums like GitHub Discussions
as the community grows.

To contribute code or documentation,
please open a corresponding issue first before opening a pull request.
When contributing obvious fixes, you may open a pull request directly.

### Can I use $favorite_language?

Yes! The current provided tooling is in Python, but all of the underlying
data is stored as [Apache Parquet] with additional metadata in [JSON].

> Apache Parquet is an open source, column-oriented data file format designed for efficient data storage and retrieval.
> It provides efficient data compression and encoding schemes with enhanced performance to handle complex data in bulk.
> Parquet is available in multiple languages including Java, C++, Python, etc...

If you want to use another language, [Getting the Data] describes the files:
each match is a plain zip of an index object, which is gzipped JSON, and one
Parquet file per channel.
Tomes, economical views of the data tailored for specific analyses, are more
Parquet and JSON files, and you build them yourself from data you have
downloaded.

## Cost FAQ

### How much will AWS charge me?

_FPS Critic Inc., owner of PureSkill.gg, is not liable for any AWS costs you incur._

You pay AWS for each request and for each GB you download. We pay for storing the
data. We provide the measurements below for convenience,
but we do not guarantee their accuracy or applicability to your AWS account.

Measured on 2026-12-28, at AWS's list price of $0.09 a GB for data leaving AWS:

| What           | How big                               | Downloading it once |
| -------------- | ------------------------------------- | ------------------- |
| One match      | about 13 to 16 MB, one zip            | well under a cent   |
| One recent day | about 90 to 1,700 matches; 1 to 28 GB | $0.10 to $2.50      |
| All of it      | 48,076 matches, 0.86 TB               | about $80           |

- **Requests are a small part.** A match is one object, and 1,000 downloads cost
  less than a cent.
- **Inside AWS us-east-1, the transfer is free.** Work on the data from a machine
  in that region and you skip the $0.09 a GB.
- **Matches older than 60 days** sit in a cheaper storage class that charges $0.01
  a GB to read, which may be added to your bill.

[Matches per Day] has each day's size. Check the current [S3 pricing] before a
large download.

### How should I optimize my costs?

1. **Start with one day,** and work out how much data you need from there.
2. **Download to a machine in us-east-1** if you need a lot of it.
3. **Download each match once.** `aws s3 sync` skips the files you already have, so
   keep the zips until you are done with the download.
4. **Skip `player_vector` and `player_status` unless you need per-tick
   telemetry.** A match comes whole, but you can delete them after unzipping.
   `player_vector` alone is about 9 MB of a recent match's 15 MB.
5. **Build a [tome][dsdk] from what you downloaded.** A tome is a slice of
   features across many matches, small enough to keep around, and the
   [Quickstart] makes one.

### Where can I get financial support?

- If you are a student, ask your department or advisor if they can support you.
- If you are a professional data scientist, ask your organization
  if they can fund this as a hackathon project or self-guided learning project.
- Ask AWS for credits.
  Your company, organization, university, or department may
  have a relationship with AWS.
  If not, talk to your AWS account manager and they may help you get some credits.
- Talk to us. We can't promise financial support, but we can brainstorm a solution together.

[pureskill.gg competitive gameplay data set]: ./adx/cs2/csds/
[tutorial]: https://github.com/pureskillgg/makenew-pyskill/blob/master/README.rst#-start-with-the-tutorial
[quickstart]: ./adx/cs2/csds/quickstart.md
[getting the data]: ./adx/cs2/csds/getting-the-data.md
[cc by-nc-sa 4.0]: https://creativecommons.org/licenses/by-nc-sa/4.0/
[access]: ./adx/cs2/csds/getting-the-data.md#access
[anonymization]: https://github.com/pureskillgg/csgo-dsdk/blob/master/pureskillgg_csgo_dsdk/scrubber/scrub_pii.py
[pii removal]: ./adx/cs2/csds/pii-removal.md
[matches per day]: ./adx/cs2/csds/revision-stats.md
[email]: mailto:contact@pureskill.gg
[apache parquet]: https://parquet.apache.org/
[json]: https://www.json.org/
[dsdk]: https://github.com/pureskillgg/dsdk
[csgo-dsdk]: https://github.com/pureskillgg/csgo-dsdk
[docs]: https://github.com/pureskillgg/docs
[makenew-pyskill]: https://github.com/pureskillgg/makenew-pyskill
[datascience-showcase]: https://github.com/pureskillgg/datascience-showcase
[semver]: https://semver.org/
[pep 440]: https://peps.python.org/pep-0440/
[discord]: https://pureskill.gg/discord
[tutorial requirements]: https://github.com/pureskillgg/makenew-pyskill#requirements
[python]: https://www.python.org/
[uv]: https://docs.astral.sh/uv/
[poetry]: https://python-poetry.org/
[pyenv]: https://github.com/pyenv/pyenv
[pyenv-win]: https://github.com/pyenv-win/pyenv-win
[s3 pricing]: https://aws.amazon.com/s3/pricing/
