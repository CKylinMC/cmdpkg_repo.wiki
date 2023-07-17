//WIP

It's easy to host your own cmand-repo, everything you need is just a simple HTTP service. You can host it on share webhosting service or Github Pages, or just a simple Github repo like this repo.

## `list.json`

Whatever your path and parent folder tree are, everything starts from a `list.json` (or anything you name it). Any client will access to this file first to get your repo informations.

A `list.json` should be looks like this:

```json
{
  "repofile": "NAME OF YOUR REPO",
  "version": 1,
  "urlbase": "https://FULL-URL-PATH-BASE/TO/ALL/YOUR/PKGS",
  "sources": {
    "SOURCE-1": "https://FULL-URL-PATH-BASE/TO/ALL/YOUR/PKGS",
    "SOURCE-2": "https://FULL-URL-PATH-BASE/TO/ALL/YOUR/PKGS",
  },
  "reposource": "PKGS-SUB-FOLDER-NAME",
  "banner": "BANNER-IF-YOU-WANT",
  "pkgs": [...]
}
```

* `repofile` - This is the name of your repo. (Shown for `<=0.7.2` version)
* `version` - Compatible version code. Due to some future changes that maybe breaking older compatible, you should use correct number of version. Now it should be `1`.
* `urlbase` - `@deprcated` This field only used for older version. It will be all pkgs parent folder path. It must be full URL path.
* `sources` - All available path to your packages. You can host pkgs on different host, just fill it here. But every source should provide same content, client will select the fastest source automatically.
* `reposource` -  