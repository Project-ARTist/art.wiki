<languages />
<translate>
== Introduction == <!--T:1-->

<!--T:2-->
When you execute <code>repo sync</code>, dozens of [[git]] repositories are updated from [http://www.github.com/cyanogenmod CyanogenMod on GitHub]. Most of these repositories are defined in CyanogenMod's build manifest, i.e. the '''default manifest'''. Any additional repositories that you would like synced can be added to a '''local manifest'''.

== The default manifest == <!--T:3-->

<!--T:4-->
The master list of all the git repositories that together comprise the CyanogenMod source code are defined in [http://github.com/CyanogenMod/android CyanogenMod's default.xml manifest]. This manifest is located under the head of the android source tree in the <code>.repo/manifests/</code> directory. The <code>.repo</code> directory was created when you first executed <code>repo init</code>.

<!--T:5-->
The manifest is formatted in [[wikipedia:xml|XML]] markup and contains information regarding which git repositories to use, where they are located on the internet, where to put them in the source code directory, and what branches of the git repositories are used. Some of these repositories are pulled, unmodified from AOSP, but most come from CyanogenMod on GitHub.

<!--T:7-->
If you wanted to change this list, you could edit <code>default.xml</code> directly. However, this would make your local copy of the manifest conflict with the official version. This could create issues when the official manifest is updated, as it would clash with your changes. This is where local manifests come into play.

<!--T:6-->
{{note|note=The manifest file itself is updated every time you do a <code>repo sync</code>. In this way, the list of all the component git repositories is kept up-to-date, along with the source.}}

== The local manifest == <!--T:9-->

<!--T:10-->
Creating a '''local manifest''' allows you to customize the list of repositories used in your copy of the source code by overriding or supplementing the default manifest. In this way, you can add, remove, or replace source code in the official manifest with your own. By including repositories (which need not even reside on GitHub) in a local manifest, you can continue to synchronize with the <code>repo sync</code> command just as you would have previously. Only now, both the official repositories from the default manifest and the additional repositories you specify will be checked for updates.

=== Adding and replacing repositories === <!--T:11-->

<!--T:12-->
To add to the contents of the default manifest, create a folder called <code>local_manifests</code> under the <code>.repo</code> directory, then create an XML file (text file with .xml extension) inside that directory. You can call the XML file anything you like, as long as it ends in <code>.xml</code>.  The default however is <code>roomservice.xml</code>.   Also, you can create separate XML files for different groups of repositories. e.g. mako.xml for Google Nexus 4 related repositories and cat-eater.xml for an unofficial device on which you're working.

<!--T:14-->
Let's start with an example which we can use to describe the syntax:
</translate>
 <code><?xml version="1.0" encoding="UTF-8"?>
 <manifest>
 
   <remote name="omap" fetch="<nowiki>git://git.omapzoom.org/</nowiki>" />
 
   <remove-project name="CyanogenMod/android_hardware_ti_omap3" />
 
   <project path="hardware/ti/omap3" name="platform/hardware/ti/omap3" remote="omap" revision="jb-dev"/>
 
 </manifest></code>
<translate>
<!--T:15-->
The first line containing <code><?xml version="1.0" encoding="UTF-8"?></code> is a standard XML declaration, telling interpreters this is an eXtensible Markup Language file. Once this is established, the <code><manifest></code> and <code></manifest></code> tags enclose some contents which the <code>repo</code> command will recognize. 

<!--T:16-->
First, a '''remote''' for [[git]] is declared and given the name "omap". In git, a remote essentially refers to a place and method for accessing a git repository. See [http://git-scm.com/book/en/Git-Basics-Working-with-Remotes here] for more info.) In this case, omapzoom.org is a site that contains special up-to-date repositories for Texas Instrument's OMAP platform. This is equivalent to the following <code>git</code> command:

</translate>
<code>git remote add omap <nowiki>git://git.omapzoom.org/</nowiki></code>
<translate>

<!--T:17-->
The next line removes a project (specifically, [http://www.github.com/cyanogenmod/android_hardware_ti_omap3 cyanogenmod/android_hardware_ti_omap3]) declared in the default manifest. After running <code>repo sync</code>, it will no longer be available in the source tree.

<!--T:18-->
The next line defines a ''new'' project. In this case, it replaces the removed project ''android_hardware_ti_omap3'' with one from Texas Instruments, using the "omap" remote that was defined above.

<!--T:19-->
When adding a new project that ''replaces'' an existing project, you should always remove that project before defining the replacement. However, not every new project need replace an existing cyanogenmod project. You can simply add a new project to the source code, such as when you want to [[Doc:_adding_your_own_app|add your own app]] to the build.

<!--T:20-->
Note that when adding new projects, there are at least three parts defined:

<!--T:21-->
* <code>remote</code> -- the name of the remote. this can be one that was defined in either the default <code>manifest</code> or <code>local_manifest.xml</code>.

<!--T:22-->
* <code>name</code> -- the name of the git project-- for github it has the format ''account_name/project_name''.

<!--T:23-->
* <code>path</code> -- where the git repository should go in your local copy of the source code.

<!--T:24-->
* <code>revision</code> -- (''optional'') which branch or tag to use in the repository. If this attribute is omitted, <code>repo sync</code> will use the revision specified by the <code><default ... /></code> tag in the default manifest.

<!--T:25-->
After creating '''.repo/local_manifests/your_file.xml''', you should be able to <code>repo sync</code> and the source code will be updated accordingly.

<!--T:31-->
{{note|note=You can use local repositories in the manifest by creating a remote that points to <code>file:///path/to/source</code>. For example: <code><remote name="local-omap" fetch="file:///home/username/myomap" /></code>}}

== Recreating CyanogenMod releases using manifests == <!--T:32-->

<!--T:33-->
CyanogenMod builds as of CM 10.0.0 include (and install locally to the device) an XML file with the exact manifest of what was used to generate them. This allows users to build an exact replica of the CM version on their device, as obtained from [http://download.cyanogenmod.com download.cyanogenmod.com]. ''Note:'' these manifests may conflict with your local manifest, so it is recommended that you move your local manifests to a backup directory.

=== Obtaining the manifest === <!--T:34-->
In order to build using this manifest, you must retrieve the file and place it in your '''.repo/manifests/''' folder. The file you pull can be renamed to whatever you like; in this example it is called '''cm-10.0.0.xml'''. You can obtain the manifest in one of two ways:

<!--T:35-->
1. Pull the file from your device:
 <code>cd /your/repo/path
 adb pull /system/etc/build-manifest.xml .repo/manifests/cm-10.0.0.xml</code>

<!--T:36-->
''OR''

<!--T:37-->
2. Extract /system/etc/build-manifest.xml from the ROM zip and place it into '''.repo/manifests''', manually.

=== Enabling the manifest === <!--T:38-->
Switch to this new manifest and enable it by typing:
 <code>repo init -m cm-10.0.0.xml
 repo sync</code>

<!--T:39-->
You now can build using the exact manifest that was used to generate your device's ROM.

<!--T:40-->
After you are done building with the special manifest, you can go back to mainline with:
 <code>repo init -m default.xml
 repo sync</code>

== Errors == <!--T:26-->

<!--T:27-->
If you receive any errors, double-check to make sure that the XML is "valid"-- that is, ensure that the file contains proper XML by verifying all < and > brackets match, and that all open quotations are closed properly, etc. Other problems may include missing values, such as not defining a remote and then using it.

== See also == <!--T:28-->

<!--T:29-->
* [http://stackoverflow.com/questions/5672394/using-a-local-manifest-xml-with-repo Stack Overflow]: ''using a local_manifest.xml with repo''
* [http://gerrit.googlesource.com/git-repo/+/master/docs/manifest-format.txt repo Manifest Format]: the official, technical documentation for repo manifests
</translate>
