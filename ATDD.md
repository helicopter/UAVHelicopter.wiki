After reading ATDD By Example:
http://www.amazon.com/ATDD-Example-Test-Driven-Development-Addison-Wesley/dp/0321784154/ref=sr_1_1?ie=UTF8&qid=1352087070&sr=8-1&keywords=ATDD+by+example

A few things stuck out to me:
- ATDD is about working closely with product management, and product stakeholders to develop acceptance tests which satisfy their requirements, and automating those acceptance tests. These represent potentially end to end high level tests which verify that the end customers requirement is met.
- ATDD should be approached from a top-down perspective. Starting with automated acceptance tests, and then adding to that unit tests, from progressively lower layers. Start at the business/service layer, and then go down from there. A top down approach to test driven development rather than bottom up.
- The book mentioned in a side note, that each package in a system should depend on packages that are more and more stable. I.e. if the UI package is constantly changing, then ideally the lower level service packages that  the UI package depends on should be more stable. If it was the other way around, then those instability would cause changes that could ripple through large portions of the system.
- The Power of Three - indicates that there should be close collaboration between three roles. The developer, the tester, and a product/business/onsite customer. 
- Smoke tests are executed BEFORE more rigorous tests. The analogy is like running smoke through a set of pipes to see if there are any leaks or blockages. Once you verify that at least smoke runs through it, then you can run more rigorous tests. 
- The book used examples from Cucumber, and FitNesse in it's examples as tools that can be used to automate acceptance testing, even at the UI layer (Selenium). 