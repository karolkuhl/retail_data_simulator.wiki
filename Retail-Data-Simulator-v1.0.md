## Introduction

The Retail Data Simulator (RDS) is a Python module which creates dummy retail data. The User defines several parameters (date range, number of products, etc.) and the code creates several dataframes which:
1. Resemble tables from a real retailer (products, baskets, transaction lines, etc.),
2. Maintain several common features of retail data (less expensive products bought more often, number of lines in a basket from the Poisson distribution, etc.) 
3. Contain (pseudo-)random data on quantities and value.

Version 1.0 of RDS is a minimum viable product. The data it produces has a date but no timestamp, it is similar to point-of-sale (POS) data (no Customer dimension), there is only one store (no Store dimension), there are no product attributes (e.g. price tiers) and no product hierarchy (e.g. categorie) and finally there are no promotions. All this will be added in the next versions of RDS.

RDS v1.0 will create good quality data suitable for testing POS reporting and analytics ideas. Warning: Go easy on the parameters or the data created might overwhelm you.

## Paramaters

RDS v1.0 has the following parameters. The User can define them
_date_first = '2018-01-01' # First date
_date_last = '2018-03-31' # Last date
_bskt_dly_ave = 50 # Daily average of the number of baskets
_bskt_dly_st_dev = 2  # Daily standard deviation of the number of baskets
_bskt_fctrs_dow = [0.9, 0.8, 0.9, 0.9, 1.1, 1.2, 0.7] # Day-of-week multiplication factors
#pd.Series(_bskt_fctrs_dow).plot.bar() # Graphical check of DOW factors
_bskt_fctrs_mon = [0.9, 0.8, 1.1, 0.9, 1.0, 0.9, 0.8, 0.9, 1.0, 0.9, 1.0, 1.2] # Monthly multiplication factors
#pd.Series(_bskt_fctrs_mon).plot.bar() # Graphical check of MON factors
_bskt_ave_num_lines = 4 # Average number of lines in basket for the Poisson ditstribution
_prod_tot_num = 100 # Total number of products
_prod_cum_prob_cnvx = 3 # Convexity cumulative probability for products distribution, natural numbers, higher value = more concentration
_prod_price_high = 50 # High end of product prices
_prod_price_low = 1 # Low end of product prices
_prod_poiss_high = 5 # High end of Poisson's distribution lambda for product quantity
_prod_poiss_low = 1 # Low end of Poisson's distribution lambda for product quantity


## Created dataframes

## Closing remarks