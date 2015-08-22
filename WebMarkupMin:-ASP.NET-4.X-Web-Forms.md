WebMarkupMin.AspNet4.WebForms package  is suitable for use in web applications written in  ASP.NET Web Forms version 4.X.

WebMarkupMin.AspNet4.WebForms contains 5 classes of Web Forms pages:

 1. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedHtmlPage">MinifiedHtmlPage</code>. Supports HTML minification only.
 2. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedXhtmlPage">MinifiedXhtmlPage</code>. Supports XHTML minification only.
 3. <code title="WebMarkupMin.AspNet4.WebForms.CompressedPage">CompressedPage</code>. Supports HTTP compression only.
 4. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedAndCompressedHtmlPage">MinifiedAndCompressedHtmlPage</code>. Supports HTML minification and HTTP compression.
 5. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedAndCompressedXhtmlPage">MinifiedAndCompressedXhtmlPage</code>. Supports XHTML minification and HTTP compression.

Below is an example of usage one of these classes:

```csharp
using System;
…

using WebMarkupMin.AspNet4.WebForms;

namespace WebMarkupMin.Sample.AspNet45.WebForms
{
	public partial class ChangeLog : MinifiedAndCompressedHtmlPage
	{
		…
	}
}

```

To disable the markup minification and HTTP compression during the page postback, you can use the `DisableMinification` and `DisableCompression` page properties:

```csharp
protected void Page_PreLoad(object sender, EventArgs e)
{
	if (IsPostBack)
	{
		DisableMinification = true;
		DisableCompression = true;
	}
}

```

Result of the markup minification and HTTP compression is recommended to cache by using the `OutputCache` directive:

```
<%@ Page Title="Change log" Language="C#" MasterPageFile="~/Site.Master" AutoEventWireup="true"
	CodeBehind="ChangeLog.aspx.cs" Inherits="WebMarkupMin.Sample.AspNet45.WebForms.ChangeLog" %>
<%@ OutputCache CacheProfile="CacheCompressedContent5Minutes" VaryByParam="*" %>
… 

```

Also in the WebMarkupMin.AspNet4.WebForms package have similar classes for master pages:

 1. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedHtmlMasterPage">MinifiedHtmlMasterPage</code>. Supports HTML minification only.
 2. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedXhtmlMasterPage">MinifiedXhtmlMasterPage</code>. Supports XHTML minification only.
 3. <code title="WebMarkupMin.AspNet4.WebForms.CompressedMasterPage">CompressedMasterPage</code>. Supports HTTP compression only.
 4. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedAndCompressedHtmlMasterPage">MinifiedAndCompressedHtmlMasterPage</code>. Supports HTML minification and HTTP compression.
 5. <code title="WebMarkupMin.AspNet4.WebForms.MinifiedAndCompressedXhtmlMasterPage">MinifiedAndCompressedXhtmlMasterPage</code>. Supports XHTML minification and HTTP compression.

Below is an example of usage one of these classes:

```csharp
using System;
…

using WebMarkupMin.AspNet4.WebForms;

namespace WebMarkupMin.Sample.AspNet45.WebForms
{
	public partial class Site : MinifiedAndCompressedHtmlMasterPage
	{
		…
	}
}
```

Сlasses of the Web Forms pages and master pages cannot be used together.