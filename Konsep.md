Berikut ini adalah konsep-konsep fitur yang telah dan akan diimplementasikan

## Konsep Inti

### 1. Company ( Perusahaan ) / Pegiat Bisnis
**Company** adalah identitas pemilik atau pengguna ERP dan tidak merepresentasikan sebagai individu.  
**Company** berelasi dengan semua entitas yang ada pada ERP.

### 2. User ( Pengguna )
**User** adalah individu yang menggunakan ERP

### 3. Role & Permission ( Peran dan Izin )
### Roles
ERP akan mengimplementasikan **Role** secara dinamis, sehingga tidak ada batasan dalam pembuatan **Role**. Namun, ada beberapa **Role** yang memang sudah di tentukan sesuai dengan entitasnya masing-masing seperti berikut :
- **Core**
	- **Super Administrator** yang dapat mengendalikan dan mengelola seluruh data
- **Selling**
	- **Sales Partner**
	- **Sales Person**
	- **POS Profile**
- **Buying**
	- **Supplier**

### Permissions
**Permission** akan disesuaikan dengan entitas yang ada dan setiap entitas minimal memiliki **permission** berikut
	- can Create (dapat Membuat)
	- can Read (dapat Membaca)
	- can Update (dapat Mengubah)
	- can Delete (dapat Menghapus)

## Konsep CRM 
Mengenal alur CRM dari Lead sampai Pembayaran (Sales)
- ### Lead
  **Lead** bisa dibilang sebagai **Potential Customer**. Artinya, mereka adalah seseorang atau sekelompok yang tertarik terhadap sesuatu yang sudah di tawarkan, biasanya mereka sudah memberikan informasi data diri seperti nama, email, telepon dan sebagainya.
  Lead dapat di teruskan atau di ubah ke entitas berikut :
	- [Opportunity (Peluang)](#opportunity)
	- [Customer (Pelanggan)](#customer)
 Logika :
 - **Lead** milik **Company** (secara sistem) dan milik **Sales Partner** atau **Sales Person** (secara individu)
 - **Lead** memiliki satu atau lebih **Address (Alamat)**.
 - **Lead** memiliki satu atau lebih **Contact (Kontak)**.
 - **Lead** dapat berubah menjadi **Opportunity**.
 - **Lead** dapat berubah menjadi **Customer**.
 - **Lead** memiliki satu atau lebih **Quotation**
 - **Lead** memiliki satu atau lebih **Item**.
	   Note: Item disini adalah produk atau layanan yang membuat mereka tertarik.

- ### Opportunity
 Opportunity adalah
	  - [Quotation](#quotation)
	  - [Sales Order](#sales-order)

- ### Customer  
	- [Opportunity](#opportunity)
	- [Quotation](#quotation)
	- [Sales Order](#sales-order)

- ### Quotation
	- [Sales Order](#sales-order)

- ### Sales Order
	- Delivery Note
		- Sales Invoice
			- Payment Entry