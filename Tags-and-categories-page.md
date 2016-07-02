When you're building a blog with pretzel it's quite possible you will want to display post list by tags or categories. Here is somee example how you can do that.

## Tags

#### Step 1: Configuration template

Add `tags-template.html` file into root folder of your website. Yaml header should looks like this:

```html
---
layout : layout
title : Your blog title
list: tags
paginate: 8
paginate_link: /tag/:name/:page/
---
```

You can choose another links template as well as posts count per page.

#### Step 2: Current tag title

For each tag list page you may want to add title with tag name. It's quite easy to do:

```html
---
layout : layout
title : Your blog title
list: tags
paginate: 8
paginate_link: /tag/:name/:page/
---

<h1>{{ paginator.list_key }}</h1>
```

You can also use [data files](/Code52/pretzel/wiki/Data-Files) to make your tag title a bit more user friendly :-)

```html
---
layout : layout
title : Your blog title
list: tags
paginate: 8
paginate_link: /tag/:name/:page/
---

<h1>{{ site.data.tags[paginator.list_key].title }}</h1>
```

There is possible your data file won't contain specific tag. In this case you will see nothing. To fix this issue you can display `list_key` variable by default if there is no entry at data file for this key.

```html
---
layout : layout
title : Your blog title
list: tags
paginate: 8
paginate_link: /tag/:name/:page/
---

<h1>{{ site.data.tags[paginator.list_key].title | default: paginator.list_key }}</h1>
```

#### Step 3: Displaying post list

To display posts you have to use `paginator.posts` variable. It contains all posts for the current page, not all posts for your website.

```html
---
layout : layout
title : Your blog title
list: tags
paginate: 8
paginate_link: /tag/:name/:page/
---

<h1>{{ site.data.tags[paginator.list_key].title | default: paginator.list_key }}</h1>

{% for post in paginator.posts %}
<div>
    <h2>{{ post.title }}</h2>
    <div>{{ post.excerpt }}</div>
    <a href="/{{ post.url | prettify_url }}">Read</a>
</div>
{% endfor %}
```

#### Step 4: Next/prev

If you have more than one page with such tag you should add `prev`/`next` links to you page.


```html
---
layout : layout
title : Your blog title
list: tags
paginate: 8
paginate_link: /tag/:name/:page/
---

<h1>{{ site.data.tags[paginator.list_key].title | default: paginator.list_key }}</h1>

{% for post in paginator.posts %}
<div>
    <h2>{{ post.title }}</h2>
    <div>{{ post.excerpt }}</div>
    <a href="/{{ post.url | prettify_url }}">Read</a>
</div>
{% endfor %}

{% if paginator.total_pages > 1 %}
<a href="{{ paginator.previous_page_url | prettify_url }}">← Prev</a> |
<a href="{{ paginator.next_page_url | prettify_url }}">Next→</a>
{% endif %}
```

That's all! Now you have tags page with paging.

# Categories

Configuring page for categories is quite similar. The only difference is you have to use `categories` list type instead of `tags`. Here is complete example how to do that:

`categories-template.html`:

```html
---
layout : layout
title : Your blog title
list: categories
paginate: 8
paginate_link: /tag/:name/:page/
---

<h1>{{ site.data.tags[paginator.list_key].title | default: paginator.list_key }}</h1>

{% for post in paginator.posts %}
<div>
    <h2>{{ post.title }}</h2>
    <div>{{ post.excerpt }}</div>
    <a href="/{{ post.url | prettify_url }}">Read</a>
</div>
{% endfor %}

{% if paginator.total_pages > 1 %}
<a href="{{ paginator.previous_page_url | prettify_url }}">← Prev</a> |
<a href="{{ paginator.next_page_url | prettify_url }}">Next→</a>
{% endif %}
```