## Introduction

The Retail Data Simulator (RDS) is a Python module which creates dummy retail data. The User defines several parameters (date range, number of products, etc.) and the code creates several dataframes which:
1. Resemble tables from a real retailer (products, baskets, transaction lines, etc.),
2. Maintain several common features of retail data (less expensive products bought more often, number of lines in a basket from the Poisson distribution, etc.) 
3. Contain (pseudo-)random data on quantities and value.

Version 1.0 of RDS is a minimum viable product. The data it produces has a date but no timestamp, it is similar to point-of-sale (POS) data (no Customer dimension), there is only one store (no Store dimension), there are no product attributes (e.g. price tiers) and no product hierarchy (e.g. categorie) and finally there are no promotions. All this will be added in the next versions of RDS.

RDS v1.0 will create good quality data suitable for testing POS reporting and analytics ideas. Warning: Go easy on the parameters or the data created might overwhelm you.

## Paramaters

## Created dataframes

## Closing remarks