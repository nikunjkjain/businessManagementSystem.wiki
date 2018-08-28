Welcome to the businessManagementSystem wiki!

Queries

select * from sales_payment 

select * from sales_payment where date BETWEEN '2018-03-04' AND '2018-07-05' and customerId = 2

select * from sales_payment where date BETWEEN '2018-03-04' AND '2018-07-05' and customerId = 2

select sp.date, sp.customerId, sp.type, sp.comment, sd.salesId, sd.productId, sd.quantity, sd.lessInQuantity, sd.rate, sd.bags, 
sd.description, ((sd.quantity-sd.lessInQuantity) * sd.rate) as total 
from sales_payment sp left outer join sales_details sd 
on sp.id = sd.salesId
WHERE sp.customerId = 2
and sp.date BETWEEN '2017-03-01' and '2018-08-30'
