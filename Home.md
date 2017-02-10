Welcome to the customer-info-service wiki!

1)Create Database:
create database customer_info_db;

2)create table customer
DROP TABLE IF EXISTS customer; CREATE TABLE customer  ( cust_id  int(11) NOT NULL auto_increment, cust_name varchar(45) default NULL, cust_mobile_number varchar(10) default NULL, cust_home_address varchar(255) default NULL, cust_adhaar_number varchar(20) default NULL, cust_mail varchar(255) default NULL, date_of_registered varchar(20) default NULL, status varchar(30) default 'Activate', PRIMARY KEY (cust_id) ) ENGINE=InnoDB DEFAULT CHARSET=latin1;



CREATE TABLE patient  ( patient_id  INT(11) NOT NULL AUTO_INCREMENT, patient_name VARCHAR(45) DEFAULT NULL, patient_mobile_number VARCHAR(10) DEFAULT NULL, patient_home_address VARCHAR(255) DEFAULT NULL, patient_adhaar_number VARCHAR(20) DEFAULT NULL, patient_mail VARCHAR(255) DEFAULT NULL, date_of_registered VARCHAR(20) DEFAULT NULL, STATUS VARCHAR(30) DEFAULT 'Activate',dob DATETIME,gender VARCHAR(20),  PRIMARY KEY (patient_id) ) ENGINE=INNODB DEFAULT CHARSET=latin1;






