# Creating Releases

## Preparation

Make sure you are up to date.

```sh
git checkout master
git pull
```

## Change the version

Increment the version-number in the `pom.xml` according to the Versioning Scheme:
from
```xml
    ...
    <artifactId>online-codex</artifactId>
    <version>8.1.0</version>
    <packaging>jar</packaging>
    ...
```
to
```xml
    ...
    <artifactId>online-codex</artifactId>
    <version>8.2.0</version>
    <packaging>jar</packaging>
    ...
```

Commit the version change:

```sh
git add pom.xml
git commit -m"bumped version"
git push
```

## Create the jar

run:

```sh
mvn clean package
```

Check if it works

```sh
java -jar target/OnlineCodex.jar
```

You should also click around a bit.

## Create a Github release

visit https://github.com/OnlineCodex/OnlineCodex/releases/new

Enter the version you want to release, prefaced by a `v` in the `Tag version` field. For example: `v8.2.0`

Enter the the Release title. For example: `OnlineCodex 8.2.0`

Upload the jar file from `target/OnlineCodex.jar` to the release release.

### Create a draft release

Click `Save draft` on the release page and Post a Link to the Draft on the discord `dev-channel`.

Have someone check the jar file for breaking issues.

### Create a Changelog

Create a Changelog entry for for each issue in the `Done` column of the [dev board](https://github.com/OnlineCodex/OnlineCodex/projects/1)

The changelog should follow the scheme:

```markdown
# New features

* [A new feature](link to the issue)

# Bugfixes

* [A general bugix](link to the issue)

## Some Faction

* [Some faction specific bugfix](link to the issue)
```

The entries for the Bugfixes should describe the State after the Bug was fixed and not the Bug reports title. For example *Crashes randomly* should become *Does no longer crash randomly*.

After the Changelog is created and added to the Release all Issues in the `Done` column have to be archived (by clicking `…`).

## Publish release

If everything is fine with the release click `Publish release`

## Announce the release

Post a Link to the release on discord and pin it.
