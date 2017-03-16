```
usage: dnproj <command> [options]

operate the .*proj file in the current directory.

commands:
  new <filename> [options]   create new project.
  add <filename[:buildaction]>+ [options]
                             add files.
  rm <filename>+ [options]   remove files.
  add-ref <referencename> [options]
                             add references.
  rm-ref <referencename>+ [options]
                             remove references.
  ls [options]               show files.
  ls-ref [options]           show references.
  edit [options]             edit files and references with editor.
  conf <command> [options]   show and edit project configurations.
  item <command> [options]   show and edit build items.
  nuget <command> [options]  manage NuGet packages.
  version                    show version.
  help                       show this.

options:
  -h, -?, --help             show this.
```