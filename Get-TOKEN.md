# Get Akses TOKEN

Sebelum anda menggunakan API ini, anda perlu melampirkan TOKEN pada HEADER anda. Silakan akses 

`http://localhost/bank/getaccesstoken`

Masukan username dan password IB anda, dan ambil TOKEN pada kolom X-ACCESS-TOKEN

TOKEN ini merupakan enkripsi dari bentuk array username, password, dan tipe Bank yang di encryption kedalam bentuk base64 pada sisi server akan men dencryption kembali dan menguraikan data array yang di kirim dari hasil dencryption TOKEN tadi.
