## Introduction

The Retail Data Simulator (RDS) is a Python module which creates dummy retail data. The User can define a few parameters (date range, number of products, etc.) and the code creates several tables (Python dataframes) which:
1. Resemble real-world retailing tables (products, baskets, transaction lines, etc.),
2. Maintain several realistic features of retail data (less expensive products bought more often, number of lines in a basket from the Poisson distribution, etc.) 
3. Contain (pseudo-)random data on quantities and value.

Version 1.0 of RDS is a minimum viable product. The data it produces has a date but no timestamp, it is similar to point-of-sale (POS) data (no Customer dimension), there is only one store (no Store dimension), there are no product attributes (e.g. brands, price tiers) and no product hierarchy (e.g. categories) and finally there are no promotions. All this will be added in the next versions of RDS.

RDS v1.0 will create good quality data suitable for testing POS reporting and analytics ideas.

## Key concepts

In RDS v1.0 and this documentation the following key concepts are used:
- A **basket** (or **order** in the online world) is the set of all the **products** bought within one purchase. These products are "spread" across all the lines in the basket.
- A **line** is a virtual line on a virtual receipt. These lines can be numbered from 1 onwards (in Python from 0 onwards) reflecting the order in which the products were scanned at the cashier. 
- **Products** are what the virtual Customer has bought in given quantities and at given prices. Products have a name (e.g. "Product 00001"), a probability parameter (describing how often it appears in lines) & a quantity parameter (quantity of a product in a line is a random variable from a Poisson distribution with the mean being this parameter).

## Created dataframes

RDS v1.0 creates the following dataframes. The order in which they are created best describes the essence of RDS v1.0:
- `df_01_dates # Table 1: Dates with number of baskets` Table of days with the number of baskets for each day and several additional columns.
- `df_02_bskts # Table 2: Baskets with the number of lines (not unique products)` Table of baskets with the number of lines in each basket and several additional columns.
- `df_03_lines # Table 3: Lines in baskets without products` Table of lines (in all baskets), an interim step before attaching the products.
- `df_04_prods # Table 4: Products` Table of products with unique: product name, probability parameter, quantity parameter.
- `df_05_trans # Table 5: Transactions, i.e. lines in baskets with products (not unique), quantities and values` Final, transactional table, i.e. lines in baskets populated by products (not unique), with quantities and total value.

## Paramaters

RDS v1.0 has the following parameters. The User can define them but the also have the following default values:
1. `_date_first = '2018-01-01' # First date` This is the first day for which the data will be created.
2. `_date_last = '2018-03-31' # Last date` This is the first day for which the data will be created.
3. `_bskt_dly_ave = 50 # Daily average of the number of baskets` The total number of baskets on a given day comes from a normal distribution with this mean...
4. `_bskt_dly_st_dev = 2 # Daily standard deviation of the number of baskets` ...and this standard deviation.
5. `_bskt_fctrs_dow = [0.9, 0.8, 0.9, 0.9, 1.1, 1.2, 0.7] # Day-of-week multiplication factors` These daily (Monday-Sunday) factors introduce weekly sales seasonality.
6. `_bskt_fctrs_mon = [0.9, 0.8, 1.1, 0.9, 1.0, 0.9, 0.8, 0.9, 1.0, 0.9, 1.0, 1.2] # Monthly multiplication factors` These monthly (January-December) factors introduce annual sales seasonality.
7. `_bskt_ave_num_lines = 4 # Average number of lines in basket for the Poisson distribution` The number of lines in each basket is a random variable from a Poisson distribution with this mean.
8. `_prod_tot_num = 100 # Total number of products` Total number of products sold, fixed throughout time.
9. `_prod_cum_prob_cnvx = 3 # Convexity cumulative probability for products distribution, natural numbers, higher value = more concentration` Products are not equally likely to populate lines in baskets. The likelihood, or beter product probability is defined with a function (in order to avoid specifying many numbers). The higher this parameter, the more likely it is that top products populate lines in baskets.
10. `_prod_price_low = 1 # Low end of product prices` Product prices range from this value...
11. `_prod_price_high = 50 # High end of product prices` ...to this value. They are negatively correlated with product probabilities. 
12. `_prod_poiss_low = 1 # Low end of Poisson's distribution mean for product quantity` The quantity of a given product, in a given line is a random variable from a Poisson distribution with the mean specific for each product. Similar to product prices, these means are negatively correlated with the product probabilities and they range from this value...
13. `_prod_poiss_high = 5 # High end of Poisson's distribution mean for product quantity` ...to this value.

## Using the module

The following steps are required to use the RDS module:
1. Download the RDSv1.py file to your computer.
2. Import it to Python.
3. Execute the following command for default data: `xxx` or alternatively provide new values of one or more of the parameters above, e.g. `yyy`

## Closing remarks

Feel free to use this code as needed but go easy on the parameters - the data created might overwhelm you. Get in touch if you would like to contribute to the next versions of the RDS.

