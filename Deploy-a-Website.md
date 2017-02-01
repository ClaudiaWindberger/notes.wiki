# HOST WITH GITHUB

## Create repo with following naming
```command
project.github.io
```

## Navigate to project folder and activate Git
```
git init
```

## Show git which repo you want to store the project
```
git remote add origin https://github.com/your-user-name/project.github.io.git
```
The remote is the URL of the repo that will store your site's contents.
The origin is an alias for the remote. This means that instead of having to always type the lengthy remote URL over and over again, you can simply refer to it as origin later on.

Check if it has been successfully added
```
git remote -v
```

## Choose what files you want to add and commit
```
git add .
```
Adds all of the files

```
git commit -m "Save my work"
```

## Push files to your repo
```
git push -u origin master
```

# WHAT WE NEED TO DO
1. Create an AWS account and access Route 53
2. Purchase a domain name
3. Access the Hosted Zone for that domain name
4. Confirm the NS (name server) records
5. Create A and CNAME records
6. Use dig to display information about your domain name

# PURCHASE A URL WITH Amazon Web Services (AWS) 
https://aws.amazon.com.

Products -> Amazon Route 53
Type URL without www

# CONNECT URL TO GITHUB WEBSITE
1. In repo: new file
2. Name it CNAME
3. In the editor type in purchased URL (with www) and commit
5. Open repo settings and scroll down to GitHub pages - check if it has been published
6. Create DNS records: Route 53 -> go to Hosted Zones on left side and click on domain name
7. Save the name servers somewhere
8. On the left side click on Registered domains and your domain
9. Create an Address record, which directs a domain to an IP: Click "Create Record Set"
10. Leave name blank and set type to "A - IPv4 address"
11. In value enter GitHubs IP addresses: 
192.30.252.153
192.30.252.154
12. Create sub domain for www address: Create record set
13. As name enter "www" and choose "CNAME - Canonical name" as type
14. Enter the URL github assigned to you for CNAME: your-user-name.github.io

You've now created two DNS records: an A record for yourcustomdomain.com and a CNAME record for www.yourcustomdomain.com. Let's make sure they both work.

We can also use the dig command in the terminal to look up your domain name and make sure that the CNAME and A records were properly set.

```
ig www.yourcustomdomain.com
```
If all is correct, you should see an A (for A record) in the output along with the two IP addresses we added for the A record.

You should also see CNAME in the output along with your custom domain name and the GitHub default domain name.




