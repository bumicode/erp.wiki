Berikut ini adalah konsep-konsep fitur yang telah dan akan diimplementasikan

## Core Concept

### 1. Company ( Perusahaan ) / Pegiat Bisnis
**Company** adalah identitas pemilik atau pengguna ERP dan tidak merepresentasikan sebagai individu.  
**Company** berelasi dengan semua entitas yang ada pada ERP.

### 2. User ( Pengguna )
**User** adalah individu yang menggunakan ERP

### 3. Role & Permission ( Peran dan Izin )
ERP akan mengimplementasikan **Role** secara dinamis, sehingga tidak ada batasan dalam pembuatan **Role**.

- **Role** generate otomatis yaitu Super Administrator yang dapat mengendalikan dan mengelola seluruh data  
- **Permission** akan disesuaikan dengan entitas yang ada dan setiap entitas minimal memiliki **permission** berikut
	- can Create
	- can Read
	- can Update
	- can Delete   

## CRM Concept
Mengenal alur CRM dari Lead sampai Pembayaran (Sales)
- ### Lead
  Lead dapat di teruskan ke entitas berikut :
	- [Opportunity](#opportunity)
	- [Customer](#customer)

- ### Customer  
	- [Opportunity](#opportunity)
	- [Quotation](#quotation)
	- [Sales Order](#sales-order)

- ### Opportunity
	- [Quotation](#quotation)
		- [Sales Order](#sales-order)

- ### Quotation
	- [Sales Order](#sales-order)

- ### Sales Order
	- Delivery Note
		- Sales Invoice
			- Payment Entry