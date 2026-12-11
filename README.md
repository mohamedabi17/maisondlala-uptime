# maisondlala-uptime

Every 10 minutes, GitHub checks two things:
- https://maisondlala.com/ answers with status 200 (after redirects);
- https://api.maisondlala.com/dlala_auction/health/ready answers `"ready":true`.

**When it alerts:** after three failed tries, about one minute apart. The run then fails, and GitHub emails the owner of this repository.

**What it doesn't do:** it holds no secret and changes nothing on the site.

**Every day at 08:00 (Paris), a second check runs. It verifies three things:**
- a member can open a timed sale in France;
- prepaid labels are offered;
- the terms in force answer.

If one of them fails, GitHub emails the owner.
