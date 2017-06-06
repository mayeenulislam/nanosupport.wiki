After [Issue #20](https://github.com/nanodesigns/nanosupport/issues/20) we were informed that, the Knowledgebase (KB) Doc URLs were acting like below:

```
http://example.com/knowledgebase/{document-url}
```

But the user did nest the article under KB Category and might be under one or multiple sub-categories. So the user's desired URL structure was:

```
http://example.com/knowledgebase/{category}/{sub-category}/{document-url}
```

After **version 0.4.0** the feature was introduced.

So the following checkbox (**Add Categories to the URL**) will enable the feature:<br>
![kb-url-rewrite](https://user-images.githubusercontent.com/4551598/26849116-c10b28da-4b24-11e7-8584-7a477d0476cd.png)

The URL rewrite will enable `n` numbers of KB Categories nesting before a `{document-url}`:

```
http://example.com/knowledgebase/{category-1}/{document-url}
http://example.com/knowledgebase/{category-1}/{category-2}/{document-url}
http://example.com/knowledgebase/{category-1}/{category-2}/.../{category-n}/{document-url}
```

But Red Alert:
> **☠️ CAUTION ☠️**<br>
> Changing public URL might lead huge amount of 404 errors, and can affect SEO, if not properly redirected.

So, if you use the feature, use it before it's too late, or take proper action to redirect KB Document URLs to the newly created URLs.

Above all, use it with caution.