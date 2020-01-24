## Question
### What is the recommended approach towards multi-tenant databases in MongoDB?
1. All tenants in the same collection, using tenant-specific fields for security?
2. Collection per tenant in a single shared DB?
3. Database per tenant?

*** 

While making my research I found this article on mongodb support site (way back added since it's gone) [https://web.archive.org/web/20140812091703/http://support.mongohq.com/use-cases/multi-tenant.html](https://web.archive.org/web/20140812091703/http://support.mongohq.com/use-cases/multi-tenant.html)

The guys stated to avoid 2nd options at any cost, which as I understand is not particularly specific to mongodb. My impression is that this is applicable for most of the NoSQL dbs (CoachDB, Cassandra, CouchBase Server, etc.) due to the specifics of the database design. 

Collections (or buckets or however they call it in different DBs) are not the same thing as security schemas in RDBMS despite they behave as container for documents they are useless for applying good tenant separation. I couldn't find NoSQL database that can apply security restrictions based on collections.

**I would recommend 1st option when:**
* You have enough time and resources to deal with the complexity of the design, implementation and testing of this scenario.
* If you are not going to have much differences in structure and functionality in the database for different tenants.
* Your application design will allow tenants to make only minimal customizations at runtime.
* If you want to optimize space and minimize usage of hardware resources.
* If you are going to have thousands of tenants.
* If you want to scale out fast and at good cost.
* If you are NOT going to backup data based on tenants (keep separate backups for each tenant). It is possible to do that even in this scenario but the effort will be huge.

**I would go for variant 3 if:**
* You are going to have small list of tenants (several hundred).
* The specifics of the business requires you to be able to support big differences in the database structure for different tenants (e.g. integration with 3rd-party systems, import-export of data).
* Your application design will allow customers (tenants) to make significant changes in the application runtime (adding modules, customizing the fields etc.).
* If you have enough resources to scale out with new hardware nodes quickly.
* If you are required to keep versions/backups of data per tenant. Also the restore will be easy.
* There are legal/regulatory restrictions that forces you to keep different tenants in different databases (even data centers).
* If you want to fully utilize the out-of-the-box security features of mongodb such as roles.
    There are big differences in matter of size between tenants (you have many small tenants and few very large tenants).

## References
* [What is the recommended approach towards multi-tenant databases in MongoDB?](https://stackoverflow.com/questions/2748825/what-is-the-recommended-approach-towards-multi-tenant-databases-in-mongodb)