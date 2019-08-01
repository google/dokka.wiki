# *** These notes are deprecated as of July 2019 and are only kept here for posterity ***

Here are some notes on this fork of Dokka.

# Version code

The version code is based on the version code of the [upstream / main Dokka repo](https://github.com/Kotlin/dokka) with number appended to reflect the changes specific to this fork.  A `git tag` is created each time this version code changes in [`gradle.properties`](https://github.com/google/dokka/blob/devsite-with-java-layout-html/gradle.properties).

The format looks like this: 
`<upstream_version>-g<XXX>`, where XXX is a three digit number

The specific version code as of this writing is `0.9.17-g001`.

Previously, before April 11, 2019, the version code format was `<upstream_version>-g<YYYYMMDD date>`.  The last release using that version code was [`0.9.17-g20190326`](https://github.com/google/dokka/milestone/2?closed=1)