# SELinux Userspace release process

1. Review Github permissions for team members & roll Github Actions secrets for [testing-farm](https://testing-farm.io).

2. For an async release prepare a release branch

    If the main branch contains new features but it's necessary to create an async/security release without them, prepare a release branch first.
    E.g. for 3.12.1 release do:

        git checkout -b 3.12 v3.12

3. Make sure everything builds and works to the best of your ability

    Follow [README.md](README.md) and try to build and install sources to a private directory, or/and as the default system libraries and binaries. 

    Run `make test` on system with installed sources, or/and using `./scripts/env_use_destdir`

4. Check [abi-compliance-checker](http://lvc.github.io/abi-compliance-checker/) results

        TEMPDIR=$(mktemp -d)
        cd $TEMPDIR
        git clone https://github.com/SELinuxProject/selinux.git selinux-main
        cd selinux-main
        VERSION=$(cat libsepol/VERSION)
        git worktree add ../selinux-$VERSION libsepol-$VERSION
        cd ..
        
        export CFLAGS="-g -Og -pipe -Wall -Werror=format-security -Wp,-D_FORTIFY_SOURCE=2 -Wp,-D_GLIBCXX_ASSERTIONS -fexceptions -fstack-protector-strong -grecord-gcc-switches -specs=/usr/lib/rpm/redhat/redhat-hardened-cc1 -specs=/usr/lib/rpm/redhat/redhat-annobin-cc1 -m64 -mtune=generic -fasynchronous-unwind-tables -fstack-clash-protection -fcf-protection -fcommon"
        
        for i in $VERSION main; do
          cd selinux-$i
          make DESTDIR=$TEMPDIR/build-$i install install-rubywrap install-pywrap
          cd ..
        done
        
        for i in libsepol libselinux libsemanage; do
          abi-dumper -o $i-$VERSION.dump build-$VERSION/usr/lib/$i.so -lver $VERSION -public-headers selinux-$VERSION/$i/include
          abi-dumper -o $i-main.dump build-main/usr/lib/$i.so -lver main -public-headers selinux-main/$i/include
          abi-compliance-checker -l $i -old $i-$VERSION.dump -new $i-main.dump
        done

    Results are stored in `compat_reports/{libsepol,libselinux,libsemanage}/$VERSION_to_main/compat_report.html` files

5. Bump the */VERSION files (e.g. to 3.12) and commit them

        RELEASE=3.12   # for async release RELEASE=3.12.1
        find . -name VERSION | xargs sed -i "s/.*/$RELEASE/"
        find . -name setup.py | xargs sed -i "s/\(version *= *\)\".*\"/\1\"$RELEASE\"/"
        find . -name pyproject.toml | xargs sed -i "s/\(version *= *\)\".*\"/\1\"$RELEASE\"/"
        git commit -s -S -m "Update VERSIONs to $RELEASE for release."
	
6. Run `scripts/release` to generate the tags and tarballs

7. Push changes

        git push && git push --tags

8. Create release changelog and shortlog

        git shortlog <prior-release-tag>..<new-release-tag> > shortlog-<new-release-tag>.txt
	
	    git log <prior-release-tag>..<new-release-tag> > log-<new-release-tag>.txt

    Note: Since 3.12 release tags contain "v" prefix, e.g. "v3.12"

9. Create release notes document

    Call it `RELEASE-<newrelease>.txt** and fill it with release notes summarizing
    user-visible changes, important fixes, etc. 

10. Update Releases.md page

    Use the output from the release script. After   commit the updated page and
    tarballs and push selinux.wiki 

11. Create a new GitHub release

    Upload the manually-created tarballs along with the shortlog, log and RELEASE
    files - these show up as Assets under the release, see the last one at
    https://github.com/SELinuxProject/selinux/releases.  

