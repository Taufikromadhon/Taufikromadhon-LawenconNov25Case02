Nama Kandidat: Taufik Romadhon
Untuk PT Lawencon International

Project : Case02
Description : Testing https://petstore.swagger.io/#/ via API



Cara Menjalankan:
1. Lakukan Clone ke Local
2. Pastikan sudah menginstall Postman, Node, NPM, dan Newman yang memenuhi minimum requirement

A: Chaining Postman Collection
- Buka Postman
- Pastikan sudah melakukan Login Postman
- Lakukan Import dengan Klik Import
- Pilih File JSON Swagger SwaggerLawenconSQA.JSON
- Klik Kanan Pada Collection "Swagger Lawencon SQA"
- Klik Run
- Centang Sequence yang akan dirun secara berantai
- Klik Run Swagger Lawencon SQA
- Pastikan semua test pada request sukses (passed)


B: Generate Report Newman
1. Lakukan export Collection dengan click kanan pada Collection Swagger Lawencon SQA
2. Pilih More, kemudian export
3. Pilih Continue with export
4. Simpan
5. Anda masih diperbolehkan untuk Ubah sesuaikan nama dan folder yang diinginkan (misal, SwaggerLawenconSQA.JSON)
6. Buka Command Prompt (CMD) pada Windows
7. Akses direktori tempat file JSON berada via CMD
8. Eksekusi perintah berikut, tanpa tanda kutip dua "newman run SwaggerLawenconSQA.json -r htmlextra --reporter-htmlextra-export reports\result.html"
9. Newman Report berhasil digenerate



Requirements:
- Windows : 11
- Postman Windows : v11.72.9
- Node : v20.17.0
- NPM : v11.1.0
- Newman : v6.2.1