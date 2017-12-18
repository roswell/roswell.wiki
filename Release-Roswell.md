# What for this document?
Intend to share way to release Roswell at the end of 2017.
# When to release?
more than once in a month(it doesn't mean the days between release less than 31 days. if a release done 1st day of a month the next release could associated the last day of the next month.)
For release decision, check CI result ... (must be green?)

# Who'll release.
Anyone who have access right to Roswell repository.

# How

1. prepare Changelog

```
git checkout master; grep master-changelog ChangeLog || ros scripts/release.ros changelog
```

2. edit Changelog

with seeing [commit log](https://github.com/roswell/roswell/commits/master).

3. decide new version

```
ros script/release.ros prepare
```

version asked. just press enter.

4. release

```
ros script/release.ros release
git push
```

5. in case of tag not assigned.

wait until ci finish. then do below.

```
ros script/release.ros release-2
git push
git push --tags
```
