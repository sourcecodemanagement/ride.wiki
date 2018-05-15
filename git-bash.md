
OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ cd C:\Ride

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git init
Reinitialized existing Git repository in C:/Ride/.git/

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git add --all

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git commit -m "santhosh"
[master (root-commit) 51d655f] santhosh
 2 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 RT.zip
 create mode 100644 XML.zip

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git remote add origin https://github.com/sourcecodemanagement/ride.git
fatal: remote origin already exists.

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git remote add origin https://skuma52@bitbucket.bmogc.net/scm/~skuma52/ride.gi         t
fatal: remote origin already exists.

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git remote add origin
usage: git remote add [<options>] <name> <url>

    -f, --fetch           fetch the remote branches
    --tags                import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --track <branch>  branch(es) to track
    -m, --master <branch>
                          master branch
    --mirror[=<push|fetch>]
                          set up remote as a mirror to push to or fetch from


OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git remote add origin https://skuma52@bitbucket.bmogc.net/scm/~skuma52/ride.git
fatal: remote origin already exists.

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git remote add code
usage: git remote add [<options>] <name> <url>

    -f, --fetch           fetch the remote branches
    --tags                import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --track <branch>  branch(es) to track
    -m, --master <branch>
                          master branch
    --mirror[=<push|fetch>]
                          set up remote as a mirror to push to or fetch from


OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git remote add code https://skuma52@bitbucket.bmogc.net/scm/~skuma52/ride.git

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$ git push -u code master
Counting objects: 4, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 64.50 MiB | 7.15 MiB/s, done.
Total 4 (delta 0), reused 0 (delta 0)
To https://bitbucket.bmogc.net/scm/~skuma52/ride.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from code.

OFFICE+skuma52@MTCSBCCWDVWKS10 MINGW64 /c/Ride (master)
$
