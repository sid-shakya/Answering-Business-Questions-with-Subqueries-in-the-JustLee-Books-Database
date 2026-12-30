# Answering Business Questions with Subqueries in the JustLee Books Database

## Objective
This project uses SQL subqueries to answer business questions about the JustLee Books database, which stores books, authors, publishers, customers, and orders. Each query uses a result from one question as the input to another, such as an average price, a maximum shipping delay, or the publisher of a specific title. These questions show how a bookstore can compare prices, find customers who bought certain books, and track shipping performance. The skills apply to any database where a question depends on a value that must be calculated first.

## Skills Learned
- Writing single-row subqueries to compare a value with an average or minimum
- Using correlated subqueries to compare each book with others in the same category
- Using multiple-row subqueries with IN and NOT IN to filter results
- Using HAVING with a subquery to compare grouped totals
- Joining tables with subqueries to find related customers, authors, and publishers
- Calculating shipping delays by subtracting order dates from ship dates

## Tools Used
- Oracle FreeSQL (freesql.com), where the queries were written and run
- Claude, used for references and examples

## Steps

### Part 1: Books Below the Average Retail Price
This query lists each book whose retail price is lower than the average retail price of books that have been sold. The subquery finds only the ISBNs that appear in ORDERITEMS, and the outer subquery averages their retail prices. The result shows books such as BODYBUILD IN 10 MINUTES A DAY at 30.95 and REVENGE OF MICKEY at 22.

![Ref 1: Query listing titles and retail prices below the average retail price of sold books, with the first rows showing BODYBUILD IN 10 MINUTES A DAY at 30.95 and REVENGE OF MICKEY at 22.](images/ref1.png)
*Ref 1: Query listing titles and retail prices below the average retail price of sold books, with the first rows showing BODYBUILD IN 10 MINUTES A DAY at 30.95 and REVENGE OF MICKEY at 22.*

![Ref 2: Sysdate check with my name.](images/ref2.png)
*Ref 2: Sysdate check with my name.*

### Part 2: Books Cheaper Than Others in Their Category
This query compares each book's cost with the average cost of the other books in the same category. The inner query excludes the current book by checking that its ISBN is different. The results show books such as REVENGE OF MICKEY in FAMILY LIFE, with a cost of 14.2.

![Ref 3: Query listing books whose cost is lower than the average cost of other books in the same category, showing titles, categories, and costs.](images/ref3.png)
*Ref 3: Query listing books whose cost is lower than the average cost of other books in the same category, showing titles, categories, and costs.*

![Ref 4: Sysdate check with my name.](images/ref4.png)
*Ref 4: Sysdate check with my name.*

### Part 3: Orders Shipped to the Same State as Order 1014
This query finds the ship state of order 1014 with a subquery, then lists the other orders that shipped to that state. The result shows order 1007, shipped to Austin, TX. The query uses order 1014 as the reference, as the question asks.

![Ref 5: Query returning orders that shipped to the same state as order 1014, showing order 1007 in AUSTIN, TX.](images/ref5.png)
*Ref 5: Query returning orders that shipped to the same state as order 1014, showing order 1007 in AUSTIN, TX.*

![Ref 6: Sysdate check with my name.](images/ref6.png)
*Ref 6: Sysdate check with my name.*

### Part 4: Orders with a Higher Total Than Order 1008
This query groups ORDERITEMS by order and calculates each order's total from quantity times paid price. The HAVING clause keeps only the orders whose total is greater than the total for order 1008. The results list each order and its total.

![Ref 7: Query grouping order items by order, with HAVING keeping orders whose total is greater than the total for order 1008.](images/ref7.png)
*Ref 7: Query grouping order items by order, with HAVING keeping orders whose total is greater than the total for order 1008.*

![Ref 8: Sysdate check with my name.](images/ref8.png)
*Ref 8: Sysdate check with my name.*

### Part 5: Authors of the Most Purchased Books
This query first finds the ISBN with the largest total quantity sold, using a subquery with MAX and SUM in a HAVING clause. The outer query then finds the authors of that book through BOOKAUTHOR and AUTHOR. The result shows Jack Baker.

![Ref 9: Query returning the author of the most frequently purchased book, showing Jack Baker.](images/ref9.png)
*Ref 9: Query returning the author of the most frequently purchased book, showing Jack Baker.*

![Ref 10: Sysdate check with my name.](images/ref10.png)
*Ref 10: Sysdate check with my name.*

### Part 6: Books in Customer 1007's Categories
This query finds the categories of the books customer 1007 bought, then lists books in those categories. The NOT IN condition removes the books that customer 1007 has already bought. The results show three books: BUILDING A CAR WITH TOOTHPICKS, HANDCRANKED COMPUTERS, and PAINLESS CHILD-REARING.

![Ref 11: Query listing books in the same categories as customer 1007 purchases, excluding books the customer already bought, showing three titles.](images/ref11.png)
*Ref 11: Query listing books in the same categories as customer 1007 purchases, excluding books the customer already bought, showing three titles.*

![Ref 12: Sysdate check with my name.](images/ref12.png)
*Ref 12: Sysdate check with my name.*

### Part 7: Longest Shipping Delay
This query subtracts the order date from the ship date for each order. A subquery finds the maximum delay, and the outer query returns the city and state for the order that matches it. The result shows Trenton, NJ.

![Ref 13: Query returning the shipping city and state for the order with the longest shipping delay, showing TRENTON, NJ.](images/ref13.png)
*Ref 13: Query returning the shipping city and state for the order with the longest shipping delay, showing TRENTON, NJ.*

![Ref 14: Sysdate check with my name.](images/ref14.png)
*Ref 14: Sysdate check with my name.*

### Part 8: Customers Who Bought the Least Expensive Book
This query finds the lowest retail price in the BOOKS table with a subquery. It then joins CUSTOMERS, ORDERS, and ORDERITEMS to find the customers who ordered books at that price. The results show Steve Schell, Tammy Giana, and Becca Nelson.

![Ref 15: Query returning the customers who ordered the least expensive book, showing Steve Schell, Tammy Giana, and Becca Nelson.](images/ref15.png)
*Ref 15: Query returning the customers who ordered the least expensive book, showing Steve Schell, Tammy Giana, and Becca Nelson.*

![Ref 16: Sysdate check with my name.](images/ref16.png)
*Ref 16: Sysdate check with my name.*

### Part 9: Customers Who Bought Books by James Austin
This query joins ORDERS and ORDERITEMS, then uses a subquery to find the ISBNs of books written or co-written by James Austin. COUNT with DISTINCT on the customer number counts each customer once. The result is 5 customers.

![Ref 17: Query counting distinct customers who ordered books written or co-written by James Austin, showing a count of 5.](images/ref17.png)
*Ref 17: Query counting distinct customers who ordered books written or co-written by James Austin, showing a count of 5.*

![Ref 18: Sysdate check with my name.](images/ref18.png)
*Ref 18: Sysdate check with my name.*

### Part 10: Books from the Publisher of The Wok Way to Cook
This query finds the publisher ID of THE WOK WAY TO COOK with a subquery, then lists every book with that publisher ID. The results show four books from publisher 4: BODYBUILD IN 10 MINUTES A DAY, COOKING WITH MUSHROOMS, THE WOK WAY TO COOK, and HOW TO GET FASTER PIZZA.

![Ref 19: Query listing books with the same publisher ID as The Wok Way to Cook, showing four titles with publisher ID 4.](images/ref19.png)
*Ref 19: Query listing books with the same publisher ID as The Wok Way to Cook, showing four titles with publisher ID 4.*

![Ref 20: Sysdate check with my name.](images/ref20.png)
*Ref 20: Sysdate check with my name.*

### Part 11: Reflection on Using AI
I used Claude for this assignment, mainly to get references and examples. It was most useful when it gave me examples I could follow. It was less helpful, and sometimes misleading, when it gave me material that did not relate to the question, did not make sense to me, or was too complicated. I ignored those answers. I only trusted SQL after I cross-checked it against the course slides, and I changed column names to match my own tables, since the AI often guessed them wrong. I rejected any query that did not relate to my question. Next time I will keep the same approach of using two separate chats, one for examples and one for troubleshooting.
