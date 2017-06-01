## SkinObject usage

Register skinobject control in a skin file (replace `{{ProjectName}}` with your project name):

```ASP.NET
<%@ Register TagPrefix="myprefix" TagName="{{ProjectName}}" Src="~/DesktopModules/{{ProjectName}}/{{ProjectName}}/{{ProjectName}}.ascx" %>
```

Reference it within skin file:

```ASP.NET
<myprefix:{{ProjectName}} runat="server" CssClass="alert alert-info" />
```