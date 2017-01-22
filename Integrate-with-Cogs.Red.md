Cogs.Red has an API [which is described here](https://orels1.github.io/Red-Portal/)

But I thought that it might be useful to highlight some of the more common methods for you.

***

### Table of contents

- [Schemas](#schemas)
  - [Repo](#repo)
  - [Cogs](#cog)
- [Applications](#applications)
  - [Search](#search)

***

## Schemas

But first, let's take at look what data is available for cogs and repos.

### Repo

This is a response for a single repo on the `/api/v1/repo/:repoName`

```json
{
    "error": false,
    "results": {
        "_id": "587d62b4c54cad51845ae101",
        "name": "ORELS-Cogs",
        "__v": 4,
        "description": "Repository of mainly gaming/data based cogs, with a bit of some fun stuff. Use as you like.",
        "short": "Data scraping cogs with a bit of extra",
        "links": {
            "_self": "/api/v1/repo/ORELS-Cogs",
            "_update": "/api/v1/repo/ORELS-Cogs/fetch",
            "self": "cogs/repo/ORELS-Cogs/",
            "github": {
                "self": "https://github.com/orels1/ORELS-Cogs",
                "_update": "https://api.github.com/repos/orels1/ORELS-Cogs/contents/info.json?ref=master"
            }
        },
        "type": "unapproved",
        "parsed": false,
        "cogs": [],
        "author": {
            "name": "orels",
            "url": "https://github.com/orels1"
        }
    }
}
```

The most useful parts are:

- Array of cogs inside `cogs` field
- Dict (object) with `links`, that can help you navigate the api further

[Documentation for all the fields in the API docs](https://orels1.github.io/Red-Portal/#api-repo-getRepo)

### Cog

This is what a typical cog looks like, this schema is relevant either for cogs inside repos, or single cogs on the other endpoints.

This is a response for `/api/v1/cogs/cog/:repoName/:cogName`

```json
{
    "error": false,
    "results": {
        "links": {
            "github": {
                "_update": "https://api.github.com/repos/orels1/ORELS-Cogs/contents/dota/info.json?ref=master",
                "repo": "https://github.com/orels1/ORELS-Cogs",
                "self": "https://github.com/orels1/ORELS-Cogs/blob/master/dota/dota.py"
            },
            "repo": "cogs/repo/ORELS-Cogs/",
            "self": "/cogs/cog/ORELS-Cogs/dota/",
            "_update": "/api/v1/cogs/cog/ORELS-Cogs/dota/fetch",
            "_repo": "/api/v1/repo/ORELS-Cogs",
            "_self": "/api/v1/cogs/cog/ORELS-Cogs/dota"
        },
        "description": "Requires tabulate, dota2py and beautfulSoup\nInstall with:\npip3 install bs4\npip3 install dota2py\npip3 install tabulate\n\nAlso requires dota 2 api key, which you can get here: http://steamcommunity.com/dev/apikey\nYou will need to set your key with [p]dota setkey command in PM\n\nUsage:\n[p]dota hero \n Shows info about hero\n[p]dota build \n Shows most popular skillbuild\n[p]dota items \n Shows most popular items\n[p]dota online\n Shows amount of players online\n[p]dota recent \n Shows info about the latest dota match",
        "short": null,
        "author": {
            "url": "https://github.com/orels1",
            "name": "orels"
        },
        "repo": {
            "type": "unapproved",
            "name": "ORELS-Cogs"
        },
        "name": "dota"
        }
    }
}
```

Apart from obvious `short`, `description` and `name` fields, that you might wanna use in your code, the `link` dict (object) is equally useful, since you can navigate to the whole repo endpoint without the need to recreate a link by yourself.

[More detailed description can be found in the API docs](https://orels1.github.io/Red-Portal/#api-cogs-getCog)

***

## Applications

Now with general schemas out of the way - we can move to the stuff you can use the API for

### Search

The most obvious (and most useful imo) is a search endpoint which lets you find cogs and add them to your bot, without ever switching away from Discord

To search for somethin - send a `GET` request to this endpoint `/api/v1/cogs/search/:term`, `term` being the thing you want to search for.

The `term` **MUST** be encoded with `urllib` / `encodeURIComponent` or any other url encoder, or you might get wrong results.

You can also supply `offset` and `limit` get parameters, to add pagination to your code.

By default the api returns first 20 matches, so the `limit=20` and the `offset=0`.

The most common way to paginate would look like this:

- `?offset=0&limit=3` - page 1
- `?offset=3&limit=3` - page 2
- ...
- `?offset=30&limit=3` - page 11

And so on

Search results return the array (list) of [cogs](#cog)

**Search is using the `name`, as well as `description` and `short` fields for matching** (hopefully we'll move to tags in the future)

[All this is also described in the API docs](https://orels1.github.io/Red-Portal/#api-cogs-searchCog)