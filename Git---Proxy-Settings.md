# Settings

## Proxy Settings

### Method #1

Pass proxy details to git config via command line. You can do this in Linux on shell prompt and using GitBash on windows.

Step #1 Check the location of .gitconfig file

`git config --list --global --show-origin`

Step #2 Set the http and https proxy

```
git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080
git config --global https.proxy http://proxyuser:proxypwd@proxy.server.com:8080

```

* change proxyuser to your proxy user
* change proxypwd to your proxy password
* change proxy.server.com to the URL of your proxy server
* change 8080 to the proxy port configured on your proxy server

You can unset this proxy to bypass proxy at any point of time by executing :

`git config --global --unset http.proxy`

Finally, to check the currently set proxy:

`git config --global --get http.proxy`

In case your password contains any special characters like @, you can replace it by using ascii character.
Suppose your password is **passwd@123**  , you can use 

@  - %40
$ - %24
Spaces in the proxypwd should be encoded as "+". eg "My Password" should be entered as "My+Password".

```
git config --global http.proxy http://proxyuser:passwd%40123@proxy.server.com:8080
```

### Method #2

You can also set http proxy by editing the .gitconfig file typically found in your home directory.

Copy the below content to .gitconfig:

```
[http]
    proxy = http://proxyuser:proxypwd@proxy.server.com:8080
    sslverify = false
[https]
    proxy = http://proxyuser:proxypwd@proxy.server.com:8080
    sslverify = false
[user]
    name = myGitUser
    email = myGitUser@gmail.com
[url "https://"]
    insteadOf = git://

```


***

**References:**

* https://www.w3schools.com/tags/ref_urlencode.asp
* https://stackoverflow.com/questions/783811/getting-git-to-work-with-a-proxy-server