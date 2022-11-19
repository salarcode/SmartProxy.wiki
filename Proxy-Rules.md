When in Smart Rules profile type, the decision to decide whether to apply to a request is made using Rules.
Rules can be defined from the Add Rule popup window or from the popup menu in the browser toolbar.

In order to understand the rules you should know their types.

![image](https://user-images.githubusercontent.com/1272095/202847091-450cd4a0-71e8-475b-985b-d820d0925ba2.png)

## Rule Types
Currently these are the types of the rules that can be used to add rules within a Smart Rule profile.

* **Host Wildcard (Match Pattern)**<br>
Uses match patterns on host name
* **Url Wildcard (Match Pattern)**<br>
Uses match patterns on url
* **Host regex**<br>
Uses regex expressions on host name
* **Url regex**<br>
Uses regex expressions on url
* **Exact Url**<br>
The exact url should match
* **DomainSubdomain**<br>
Matches root domain and all subdomains of the expression.

From this list the type `DomainSubdomain` is the one that is used when a new rule is added from the popup menu of the browser. That is the simplest and also fastest in terms of performance impact.

Let's dig into the details of each type.

### DomainSubdomain

This type of rule only requires the `Rule Source Domain` which lets call it rule expression here.
The rule is very simple, host name will be used to match the rule expression and also its subdomains.

| DomainSubdomain | Match | Doesn’t Match |
| -------- | -------- | -------- |
| example.com | example.com <br> www.example.com <br> sub.example.com <br> sub1.sub2.example.com <br> example.com:80 <br> sub.example.com:80 <br> example.com:443 <br> sub.example.com:443 | example.com:2030 <br> xample.com <br> example.net  |
| sub.example.com | sub.example.com <br> sub2.sub.example.com:80 | other.example.com <br> sub.example.com:2020 |
| example.com:8080 | example.com:8080 <br> sub.example.com:8080 | example.com:80 <br> example.com:443 |

**Note:** 80 and 443 are the scheme's default port and if the rule doesn't specify port number these defaults may apply.



### Host Wildcard (Match Pattern)
TBC...
### Url Wildcard (Match Pattern)
TBC...
### Host regex
TBC...
### Url regex
TBC...
### Exact Url
TBC...
