---
sidebar_label: 'Managing software libraries'
title: Managing software libraries
description: "How to add and manage Java library files (.jar files) in the Java Agent class path, including directory and file-based configuration approaches."
tags:
  - Procedural
  - System Administrator
  - Agents
---

# Managing software libraries

## What is it?

For the Java Agent to run a Java class, the required library files (`.jar` files) must be loaded into the agent's class path before the job runs. The agent loads these libraries when it starts.

- Use the library directory approach when you want a simple, folder-based method of managing libraries — copy `.jar` files into the directory and restart the agent
- Use the library file approach when you need precise control over which libraries are loaded and where they are located on the file system

During the Java Agent startup, the library files (`.jar` files) are loaded into the class path by either placing a copy of the required `.jar` files in a defined library directory or entering the full path and filename in a file that the agent uses to determine where the `.jar` files are located. For configuration details, refer to [Java Agent Configuration](../administration/configuration-file.md).

- **Library directory**: The agent adds every file in the directory to the class path. If the directory does not exist, the agent creates it at startup.
- **Library file**: Each line of the file holds the full path and name of one library. The agent ignores blank lines. If a listed library does not exist, the agent logs `Library file <jar file name> not found` and continues with the next line.

The agent reads the library directory or library file only at startup. Libraries that you add while the agent is running are not in the class path until the agent restarts.

## Adding libraries

When adding a new Java job to the OpCon environment, all library files (`.jar` files) that the job requires must be added to the Java Agent that will run the job before the job is released.

To add libraries to the Java Agent, complete the following steps:

1. Add the libraries using the approach the agent is configured for:
   - **LibrariesDirectory approach**: Copy the required `.jar` files to the defined library directory.
   - **LibrariesFileName approach**: Edit the file and add the full path and name of each library on its own line.
2. Restart the **SMA OpCon Java Agent \<CPU\>** service in **Services**.

The agent loads the new libraries into the class path. Each library appears in the agent log as `Adding library <jar file name> to the classpath`.

## FAQs

**Do I need to restart the Java Agent after adding a new library?**
Yes. The agent reads the library directory or library file only when it starts. Restart the agent service so that it loads the new library into the class path.

**How do I know which approach my agent uses?**
Check the `LibrariesInFile` setting in the `Agent.config` file. If it is set to `N`, the agent uses the directory approach (`LibrariesDirectory`). If it is set to `Y`, the agent uses the file approach (`LibrariesFileName`).

**What happens if a required library is missing when a job runs?**
The agent logs a `Library file <jar file name> not found` message during startup, or logs `Class <name> not found in libraries` at run time. The job fails. Add the missing `.jar` file to the configured library directory or library file, restart the agent, and verify the library appears in the agent's class path before releasing the job.

**Can I use both the directory and file approaches at the same time?**
No. The `LibrariesInFile` setting selects one approach. Set it to `N` to use the directory approach or `Y` to use the file approach.

## Glossary

**Class path** — The list of directories and `.jar` files that the JVM searches when loading Java classes. The Java Agent builds this list from the configured library source when it starts.

**LibrariesDirectory** — The `Agent.config` setting that defines the directory where `.jar` files are stored when using the directory approach. Only the directory name is entered — the directory is in the agent's data directory, next to the `log` and `JobOutput` folders.

**LibrariesFileName** — The `Agent.config` setting that defines the full path and name of the file listing library paths when using the file approach. Required when `LibrariesInFile` is set to `Y`.

**LibrariesInFile** — The `Agent.config` setting that controls which library loading approach the agent uses. `N` uses the directory approach; `Y` uses the file approach.

## Related topics

- [Java Agent configuration file](../administration/configuration-file.md)
- [Running Java classes](./java-classes.md)
