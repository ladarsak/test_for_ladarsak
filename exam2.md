## SQL Exam. Module 2. For testing Git
1. select * from company
where status = 'closed';
2. select funding_total
from company
where country_code = 'USA'
and category_code = 'news'
order by funding_total desc
3. select sum(price_amount)
from acquisition
where term_code = 'cash'
and acquired_at between '2011.01.01' and '2013.12.31'
4. select first_name,
        last_name,
        network_username
from people
where network_username like 'Silver%'
5. select * from
people
where network_username like '%money%'
and last_name like 'K%'
6. select country_code,
        sum(funding_total)
from company
group by country_code
order by sum(funding_total) desc
7. select funded_at,
        min(raised_amount),
        max(raised_amount)
from funding_round
group by funded_at
having min(raised_amount) <> 0
and min(raised_amount) <> max(raised_amount)