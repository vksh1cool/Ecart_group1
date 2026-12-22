# Ecart_group1

A Java web shop built as a group exercise, with servlets, data access classes and an embedded Derby database.

## What is inside

| Folder or file | What it holds |
|---|---|
| src/main/ | Java sources and web pages |
| src/main/java/dao/ | Data access classes and their tests |
| doc/ | Generated Java documentation |
| Ecart/ | Derby database files |
| sql.txt | Table definitions |

## How to run it

Import into Eclipse as a dynamic web project (Java 11, Servlet 4.0).
Run it on Apache Tomcat 9. The library paths in `.classpath` are local to the original machine, so point them at your own Derby, servlet and log4j jars.

## How to test it

Run the DAO test classes under `src/main/java/dao/` from the IDE.

## How it deploys

Nothing deploys automatically from this repo.

## Where the notes are

- sql.txt
- doc/
