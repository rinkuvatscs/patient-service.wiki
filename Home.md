Welcome to the customer-info-service wiki!

1)Create Database:
create database customer_info_db;

2)create table customer
DROP TABLE IF EXISTS customer; CREATE TABLE customer  ( cust_id  int(11) NOT NULL auto_increment, cust_name varchar(45) default NULL, cust_mobile_number varchar(10) default NULL, cust_home_address varchar(255) default NULL, cust_adhaar_number varchar(20) default NULL, cust_mail varchar(255) default NULL, date_of_registered varchar(20) default NULL, status varchar(30) default 'Activate', PRIMARY KEY (cust_id) ) ENGINE=InnoDB DEFAULT CHARSET=latin1;





