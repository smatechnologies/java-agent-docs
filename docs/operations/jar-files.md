---
sidebar_label: 'JAR files'
title: Running JAR files
description: "How the Java Agent runs JAR files with the JAR operation, including the job definition fields, file name patterns, and return codes."
tags:
  - Reference
  - Automation Engineer
  - Agents
---

# Running JAR files

## What is it?

The JAR operation runs a JAR file in the same way as the `java -jar` command. The Java Agent starts a separate JVM for each run, and the JVM ends when the run completes.

- Use the JAR operation when the application is packaged as a JAR file with its own entry point, so that you do not need to define a class name
- Use the Class operation instead when you need to call a specific class or method. For more information, refer to [Running Java classes](./java-classes.md).

Unlike the Class operation, the JAR operation does not use the agent's class path. The JAR file is read from the directory defined in the job.

## Job definition fields

| Field | Description |
|--- |--- |
| **Directory Location** | The full path of the directory that contains the JAR file. |
| **Jar File Name** | The name of the JAR file to run. The name can end with `*` to match a file name pattern. |

The **JVM Arguments**, **Environment Variables**, and **Alternate JVM** definitions also apply to JAR jobs. For more information, refer to [JVM arguments, environment variables, and alternate JVM](./java-classes.md#jvm-arguments-environment-variables-and-alternate-jvm).

## How the agent runs the JAR file

The agent builds the command in this order:

1. `javaw.exe`, from the alternate JVM if one is defined, or from the JVM the agent runs on
2. The JVM arguments defined for the job
3. `-jar <Directory Location>\<Jar File Name>`

The exit code of the JVM becomes the return code of the OpCon job.

:::info Example
A job defines `C:\Apps\Billing` in **Directory Location** and `billing.jar` in **Jar File Name**. The agent runs:

```
javaw.exe -jar C:\Apps\Billing\billing.jar
```
:::

## File name patterns

When the **Jar File Name** contains `*`, the agent uses the text before the `*` as a prefix. It searches the **Directory Location** for a file whose name starts with that prefix and runs that file. Use a pattern when the JAR file name includes a version number that changes with each release of the application.

:::info Example
A job defines `billing*` in **Jar File Name**, and the directory contains `billing-4.2.1.jar`. The agent runs `billing-4.2.1.jar` and writes the following line to the job output:

```
<timestamp> : Generic Jar File (billing*) mapped to (billing-4.2.1.jar)
```
:::

If no file in the directory starts with the prefix, the agent writes `No matching Jar File (<name>) in directory (<directory>)` to the job output, and the job finishes with return code `1`.

:::caution
If more than one file in the directory starts with the prefix, the agent runs only one of them. Make the prefix specific enough to match a single file.
:::

## FAQs

**Does the JAR file need to be in the agent's library directory?**
No. The agent runs the JAR file from the **Directory Location** defined in the job.

**What does the job output show for a JAR job?**
The job output starts with the JAR file name, the JAR directory, and any JVM arguments, environment variables, and alternate JVM defined for the job, followed by the output of the JVM.

**What return code does a JAR job finish with?**
The job finishes with the exit code of the JVM that ran the JAR file. If the agent cannot start the JVM, the job finishes with return code `1`.

## Glossary

**JAR operation** — The Java Agent job operation type that runs a JAR file with the `-jar` option in a separate JVM.

**File name pattern** — A **Jar File Name** that ends with `*`. The agent runs a file whose name starts with the text before the `*`.

## Related topics

- [Running Java classes](./java-classes.md)
- [Running scripts and executables](./scripts-executables.md)
- [Java Agent machine messages](../reference/machine-messages.md)
