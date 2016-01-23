Here are two small scripts that will clone a git repo and push it plus history to a new servers.


Assumptions:

1.  The new git repo has already been configured on the new server

2.  User has permissions in both repos needed to clone old repo and push to new repo

3.  git client is installed on the server

4.  ruby is installed on the server


Usage:

copyrepo -u <url> -p <project> -r <repo> -nu <newurl> -np <newproject> -nr <newrepo>

ex: copyrepo -u git@mygit.com -p zeroglitch -r superduper -nu git@newgitserver.com -np zeroglitch.com -nr mysuperduper


copy script:

#!/bin/bash


while [[ $# > 1 ]]

do

key="$1"


case $key in

    -p|--project)

    PROJECT="$2"

    shift

    ;;

    -r|--repo)

    REPO="$2"

    shift

    ;;

    -np|--newproject)

    NEPROJECT="$2"

    shift

    ;;

    -nr|--newrepo)

    NEWREPO="$2"

    shift

    ;;

    -u |--url)

    URL="$2"

    shift

    ;;

    -nu |--newurl)

    NEWURL="$2"

    shift

    ;;

    *)

    echo "Bad Option"

    exit 

            # unknown option

    ;;

esac

shift

done



git clone $URL:$PROJECT/$REPO.git

cp moverepo.rb $REPO

cd $REPO

chmod 755 moverepo.rb

./moverepo.rb $URL $PROJECT $REPO $NEWURL $NEWPROJECT $NEWREPO 



Moverepo.rb

```
#!/usr/bin/ruby 


# url, project, repo


puts `git fetch origin`

repo=`git branch -a`


puts "transferring project......  #{ARGV[2]}"



repo.each_line do |branch|

p branch

    if (!branch.include?("HEAD") && !branch.include?("\*"))

        remotename=branch.sub('remotes/','')

        name=remotename.split("/")[1].chomp()

        puts "git checkout -b #{name} #{remotename}"

        puts `git checkout #{name} `

    end


end


puts `git remote set-url origin #{ARGV[3]}/#{ARGV[4]}/#{ARGV[5]}.git`

puts `git push -u origin master`

puts `git push --all origin`

puts `git push --tags origin`

```