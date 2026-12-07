 SELECT products, sum(reveneue)
 from t1
 order by 2 
 limit 3
----------------------------------------------------
SELECT date, avg(sales) over( ORDER BY date rows between 6 preceding and current row) 
from T1
----------------------------------
WITH cte AS (
    SELECT 
        customer_id, 
        purchase_date
    FROM purchases 
    GROUP BY ALL 
), 
cte2 AS (
    SELECT 
        customer_id, 
        purchase_date, 
        LAG(purchase_date) OVER (PARTITION BY customer_id ORDER BY purchase_date) AS lagged_date
    FROM cte
), 
cte3 AS (
    SELECT 
        customer_id,
        purchase_date,
        DATE_DIFF(purchase_date, lagged_date, DAY) AS days_diff
    FROM cte2
), 
cte4 AS (
    SELECT 
        *, 
        CASE 
            WHEN days_diff != 1 OR days_diff IS NULL THEN 1 
            ELSE 0 
        END AS is_new_streak
    FROM cte3
), 
cte5 AS (
    SELECT 
        *, 
        SUM(is_new_streak) OVER (PARTITION BY customer_id ORDER BY purchase_date) AS streak_id
    FROM cte4
),
streak_summary AS (
    SELECT 
        customer_id,
        streak_id,
        COUNT(*) AS longest_streak,
        MIN(purchase_date) AS start_date,
        MAX(purchase_date) AS end_date,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id 
            ORDER BY COUNT(*) DESC, MAX(purchase_date) DESC
        ) AS rn
    FROM cte5
    GROUP BY customer_id, streak_id
)
SELECT 
    customer_id,
    longest_streak,
    start_date,
    end_date
FROM streak_summary
WHERE rn = 1
ORDER BY longest_streak DESC, customer_id ASC;
---------------------------------------------------------------------------
with cte1 as (
    SELECT a.*, b.city as city, b.customer_name as customer_name
    FROM orders as a  left join customers as b  on a.customer_id = b.customer_id  
    where a.STATUS = 'Completed'
), 
cte2 as (select customer_id, city, customer_name, DENSE_RANK() OVER (PARTITION BY 
city ORDER BY sum(amount) desc) as city_rank 
from cte1
GROUP BY ALL 
) 
SELECT * 
FROM cte2
where city_rank < 3
order by city , city_rank, customer_id
--------------------------------------------------------------------------------
WITH RECURSIVE bounds AS (
    -- 1. Find the earliest and latest month in the dataset
    SELECT 
        DATE_TRUNC('month', MIN(order_date))::DATE AS min_month,
        DATE_TRUNC('month', MAX(order_date))::DATE AS max_month
    FROM orders
),
month_spine AS (
    -- 2. Generate every calendar month between min_month and max_month
    SELECT min_month AS month_start
    FROM bounds
    
    UNION ALL
    
    SELECT (month_start + INTERVAL '1 month')::DATE
    FROM month_spine
    CROSS JOIN bounds
    WHERE month_start < max_month
),
monthly_completed_revenue AS (
    -- 3. Aggregate completed revenue per month
    SELECT 
        DATE_TRUNC('month', order_date)::DATE AS month_start,
        SUM(amount) AS revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY 1
),
joined_revenue AS (
    -- 4. Left join onto the spine and fill missing months with 0.00
    SELECT 
        ms.month_start,
        COALESCE(mcr.revenue, 0.00) AS current_revenue
    FROM month_spine ms
    LEFT JOIN monthly_completed_revenue mcr 
        ON ms.month_start = mcr.month_start
),
lagged_revenue AS (
    -- 5. Pull previous month's revenue
    SELECT 
        month_start,
        current_revenue,
        LAG(current_revenue) OVER (ORDER BY month_start) AS prev_month_revenue
    FROM joined_revenue
)
-- 6. Calculate % change and filter for drops greater than 20%
SELECT 
    month_start,
    current_revenue,
    prev_month_revenue,
    ROUND(
        ((current_revenue - prev_month_revenue) / NULLIF(prev_month_revenue, 0)) * 100, 
        2
    ) AS pct_change
FROM lagged_revenue
WHERE prev_month_revenue IS NOT NULL
  AND prev_month_revenue > 0
  AND ((current_revenue - prev_month_revenue) / prev_month_revenue) < -0.20
ORDER BY month_start ASC;
-------------------------------------------------------------------------------------
WITH employee_manager_diff AS (
    SELECT 
        d.department_name,
        e.employee_id,
        e.employee_name,
        e.salary AS employee_salary,
        m.employee_name AS manager_name,
        m.salary AS manager_salary,
        (e.salary - m.salary) AS salary_diff
    FROM employees e
    JOIN employees m 
        ON e.manager_id = m.employee_id
    JOIN departments d 
        ON e.department_id = d.department_id
    WHERE e.salary > m.salary
),
ranked_over_earners AS (
    SELECT 
        *,
        ROW_NUMBER() OVER (
            PARTITION BY department_name 
            ORDER BY salary_diff DESC, employee_salary DESC, employee_id ASC
        ) AS rn
    FROM employee_manager_diff
)
SELECT 
    department_name,
    employee_name,
    employee_salary,
    manager_name,
    manager_salary,
    salary_diff
FROM ranked_over_earners
WHERE rn = 1
ORDER BY salary_diff DESC, department_name ASC;
------------------------------------------------------------------------------
with cte as (SELECT  customer_name,
        orders.customer_id as customer_id, 
        DATE_TRUNC('month', order_date) as month_start,
        count(order_id) as count
FROM orders left join customers on orders.customer_id = customers.customer_id
WHERE STATUS = 'completed'
GROUP BY customer_name, customer_id, month_start),
cte2 as (SELECT *, LAG(count) OVER (partititon by customer_id ORDER BY month_start) as prev_month_count
FROM cte)
SELECT * , ((count-prev_month_count)/prev_month_count)*100 as prec 
FROM cte2
where count-prev_month_count <0

--------------------------------------------------------------------------------
WITH RECURSIVE customer_month_spine AS (
    -- PART 1: ANCHOR (Iteration 0)
    SELECT 
        customer_id,
        first_month AS month_start,
        max_month
    FROM customer_bounds

    UNION ALL

    -- PART 2: RECURSIVE LOOP (Iteration 1, 2, 3...)
    SELECT 
        customer_id,
        (month_start + INTERVAL '1 month')::DATE AS month_start,
        max_month
    FROM customer_month_spine
    WHERE month_start < max_month
)




