select * from emp;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7698 BLAKE      MANAGER         7839 01-MAY-81       2850                    30
      7566 JONES      MANAGER         7839 02-APR-81       2975                    20
      7788 SCOTT      ANALYST         7566 19-APR-87       3000                    20
      7902 FORD       ANALYST         7566 03-DEC-81       3000                    20
      7369 SMITH      CLERK           7902 17-DEC-80        800                    10
      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500         10
      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400         10
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS      CLERK           7788 23-MAY-87       1100                    10
      7900 JAMES      CLERK           7698 03-DEC-81        950                    10
      7700 scott      ANALYST         7566 19-APR-87       3000                    20
      7840 MADDEN     SALESMAN        7698 17-OCT-81     1633.5       1500         30
      8888 KARTIK     ANALYST         7566 01-MAY-81     5512.5                    20
      1234 NANDAN     MANAGER              01-MAY-81       5000                    20



select * from dept;
 
    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON


select * from emp;
select * from dept;

--Find the total number of employees.
select count(ename) as total_emp from emp

--Find the highest salary.
select max(sal) highest from emp

--Find the lowest salary.
select min(sal) lowest from emp

--Find the average salary of all employees.
select avg(sal) avarage from emp

--Find the total salary paid to all employees.
select sum(sal) total from emp


Medium–Hard SQL Practice Questions (EMP & DEPT)
                                                           
                                                  Level 1: Medium problem 
1. Display the second-highest salary from the EMP table without using MAX() twice.
        select ename,hiredate, sal, no from (
                select emp.*,dense_rank() over(order by sal desc) no from emp) where no = 2;

2. Find employees who earn more than the average salary of their department.
        select \* from (select ename, sal, avg(sal) over(partition by deptno) deptavrg, deptno from emp) where sal > deptavrg;**


3. Display each department name and the total salary paid to its employees, including departments with no employees
             select d.dname, nvl(sum(e.sal), 0) total from emp e right join dept d on d.deptno = e.deptno group by                         d.dname,d.deptno;

        
5. Find employees who earn a higher salary than their manager.
      select e.ename,e.sal from emp e inner join emp m on e.MGR = m.empno where e.sal > m.sal;
          ENAME                       SAL
-------------------- ----------
KARTIK                   5512.5
scott                      3000
FORD                       3000
SCOTT                      3000
6. Display the employee name, job, department name, and location for all employees.

7. Find the departments that have more than 3  employees. 

8. Display the highest-paid employee in each department.

9. Find employees who joined before their manager.

10. Display the total salary, average salary, minimum salary, and maximum salary for each job.

11. Find employees who do not receive commission (COMM is NULL or 0).
Level 2: Medium–Hard
12. Find the third-highest distinct salary from the EMP table. ==>> select distinct sal from(select empno,ename, deptno,sal,  dense_rank() over(order by sal desc ) dns from emp) where dns = 3;

13. Display the employees who earn the highest salary in their respective jobs. ==> select * from (select emp.*,dense_rank() over(partition by job order by sal desc) rnk from emp) where rnk =1;

14. Find departments where the average employee salary is greater than the overall company average salary. ==> 

15. Display each employee's name, salary, department average salary, and the difference between their salary and department average.
    select ename, sal, dept_avg, sal - dept_avg,deptno from (
  select ename, sal,deptno, avg(sal) over(partition by deptno) dept_avg from emp);


17. Find employees who earn more than at least one manager but less than the highest-paid manager.

18. Display the top 2 highest-paid employees in each department. select empno, ename, deptno, sal from(select empno,ename, deptno, sal, dense_rank() over(partition by deptno order by sal desc) salary from emp)where salary <= 2;

19. Find employees who have the same salary as another employee in the same department.

20. Find the department with the highest total salary expenditure. = select max(summ) from(select deptno,sum(sal) over(partition by deptno) summ from emp ) ;

21. Display employees who joined in the same year as their manager.

22. Find employees whose salary is greater than the salary of every clerk in the company.
Level 3: Hard
23. Display the employee name, salary, and salary rank within their department without using a subquery.

24. Find the second-highest-paid employee in each department, handling duplicate salaries correctly.

25. Display the cumulative salary total for employees in each department, ordered by salary from lowest to highest.

26. Find employees whose salary is greater than the average salary of their job and whose department's average salary is greater than the company average.

27. Display each employee's name, manager's name, and manager's manager's name.

28. Find departments where every employee earns more than ₹1,000.

29. Find the employees who earn the same salary as the highest-paid employee in any other department.

30. Find the percentage contribution of each employee's salary to their department's total salary. =  select ename, deptno,sal,dtotal, (sal/dtotal)*100 perc from (select ename, deptno, sal,sum(sal) over(partition by deptno) dtotal from emp);

31. Identify departments where the highest salary is at least twice the lowest salary. == select deptno from (select deptno, max(sal) over(partition by deptno) high , min(sal) over(partition by deptno) low from emp) where (low*2) < high;

32. Find employees whose salary is among the top 3 distinct salaries in the entire company. == -- Find employees whose salary is among the top 3 distinct salaries in the entire company.
SQL> select ename,sal from (select ename, sal, dense_rank() over(order by sal desc) asdf from emp) where asdf <=3;


Bonus Challenge: Advanced SQL
34. Find the median salary of employees in each department.

35. Display each employee's salary and the difference between their salary and the salary of the next-highest-paid employee in the same department.

36. Find the department with the second-highest average salary. --select deptno,omg from (select deptno, dense_rank() over(order by a desc) omg from (select deptno, avg(sal) a from emp group by deptno)) where omg =2;

37. Identify employees who earn more than their department average but less than the company average.

38. Find the longest-serving employee in each department, including departments with no employees.

39. Display a report showing department name, employee count, total salary, average salary, and salary rank by department.

40. Find employees who have the same job as their manager but earn less than their manager.

41. Find the percentage of employees in each department who earn above the company average salary.

42. Display all employees who belong to the same department as the employee earning the third-highest distinct salary.


use retail

select * from customers

select * from orders

select * from order_items

select * from products

update customers set name = 'kirthi' where name = 'Ravi'

--Show each order with the customer's name" (and why Divya vanishes from this result)

select o.order_id, c.customer_id,c.name,o.status from customers c inner join orders o 
on c.customer_id = o.customer_id  order by o.order_id;

--Problem 3. Marketing wants a list of every customer, with their order_id if they have one. 
--Customers with no orders must still appear, with NULL in the order column.

select 
o.order_id,
c.customer_id,
c.name,
o.status
from customers c 
left join
orders o
on c.customer_id = o.customer_id ;

--Customers in Bengaluru: name and signup date, newest signup first.
select 
* from customers 
where city = 'Bengaluru' 
order by signup_date desc;

--Products priced between 3,000 and 40,000 inclusive that are not Accessories.
select * from products 
where price between 3000 and 40000 
and category <> 'Accessories'

--Delivered orders placed from 1 Feb 2026 up to (not including) 1 May 2026.

select * from orders
	where order_date >= '2026-02-1' 
		and  order_date < '2026-05-1'
		and status = 'delivered'

--Customers in Mysuru or Chennai who signed up after 2025-06-01.

select * from customers
where city in ('Mysuru','Chennai')
and signup_date >= '2025-06-01'

--Customers who have never placed an order.

select 
c.customer_id,
c.name,
c.signup_date,
o.order_id,
o.order_date
from customers c 
left join 
orders o 
on c.customer_id = o.customer_id
where o.order_id is null

--Line-item report for delivered orders: 
order_id, customer name, product name, quantity, line_total.

select 
o.order_id,
c.name cus,
p.name,
ord.quantity,
 ord.quantity*p.price as line_total 
from customers c 
inner join orders o on c.customer_id = o.customer_id 
inner join order_items ord on o.order_id = ord.order_id 
inner join products p on ord.product_id = p.product_id
where o.status = 'delivered'
order by line_total desc;


select o.order_id, c.name as customer,
p.name , oi.quantity, oi.quantity*p.price as line_total 
from customers c 
inner join orders o on c.customer_id = o.customer_id
inner join order_items oi on o.order_id = oi.order_id
inner join products p on oi.product_id = p.product_id
where o.status = 'delivered'

--Every customer with their count of delivered orders (Divya must show 0). Trap: 
--where does the status filter go?

select c.name, count(o.order_id) total_order 
from customers c left join orders o 
on c.customer_id = o.customer_id
where o.status = 'delivered'
group by c.name

SELECT c.name, COUNT(o.order_id) AS delivered_orders
FROM customers c
LEFT JOIN orders o
       ON o.customer_id = c.customer_id AND o.status = 'delivered'
GROUP BY c.customer_id, c.name;

--Revenue per product category.

select p.category, sum(quantity*p.price) revenue from products p 
inner join order_items oi on p.product_id = oi.product_id 
inner join orders o on oi.order_id = o.order_id 
where o.status = 'delivered' 
group by p.category

WITH delivered_items AS (
  SELECT oi.product_id, oi.quantity
  FROM order_items oi
  JOIN orders o ON o.order_id = oi.order_id
  WHERE o.status = 'delivered'
)
SELECT p.name, COALESCE(SUM(d.quantity), 0) AS units
FROM products p
LEFT JOIN delivered_items d ON d.product_id = p.product_id
GROUP BY p.product_id, p.name;
