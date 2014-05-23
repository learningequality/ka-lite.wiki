The "static" folder directly under the "kalite" directory is where static files get assembled, leading to duplicate files, which can cause confusion about which file should be edited. To exclude that directory from file matches and searches, save your project (Project > Save Project) and then edit it (Project > Edit Project), adding the `folder_exclude_patterns` key seen below:

```
{
	"folders":
	[
		{
            "path": "ka-lite",
            "folder_exclude_patterns": ["kalite/static"]
		}
	]
}
```