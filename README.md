# Review Array of Record

* Faqih Ali Rabbani
* 5025241255

-----------------
Mencoba array of record yang ada dimateri dan saya akan mencoba menjelaskannya:
```CPP
#include <iostream>
#include <string>
using namespace std;

struct Mahasiswa{
    string NRP, Nama, Jurusan;
    int umur;
    string hobi[3];
};

int main() {
    Mahasiswa mhs[3];
    
    for(int i=0; i < 3; i++){
        cout << "Data Mahasiswa ke-" << i+1 << endl;
        
        cout << "NRP        : ";
        cin >> mhs[i].NRP;
        
        cout << "Nama       : ";
        cin >> mhs[i].Nama;
        
        cout << "Jurusan    : ";
        cin >> mhs[i].Jurusan;
        
        cout << "Umur       : ";
        cin >> mhs[i].umur;
        
        cout << "Masukkan 3 Hobi;";
        for(int j=0; j < 3; j++){
            cout << "Hobi ke-" << j+1 << " : ";
            cin >> mhs[i].hobi[j];
        }
        cout << endl;
    }
        
    cout << "\n===== DATA MAHASISWA =====\n";
        
    for(int i = 0; i < 3; i++){
        cout << "\nMahasiswa  ke-" << i+1 << endl;
        cout << "NRP    : " << mhs[i].NRP << endl;
        cout << "Nama   : " << mhs[i].Nama << endl;
        cout << "Jurusan: " << mhs[i].Jurusan << endl;
        cout << "Umur   : " << mhs[i].umur << endl;
            
        cout << "Hobi   :";
        for(int j = 0; j < 3; j++){
            cout << mhs[i].hobi[j] << ", "; 
        }
    }
    return 0;
}  
```
Dengan Inputnya :
```
Data Mahasiswa ke-1
NRP        : 5025241001
Nama       : Abdurrahman
Jurusan    : Informatika
Umur       : 19
Masukkan 3 Hobi;Hobi ke-1 : Renang
Hobi ke-2 : Kulineran
Hobi ke-3 : Bola

Data Mahasiswa ke-2
NRP        : 5007241007
Nama       : Budian
Jurusan    : Mesin
Umur    : 19
Masukkan 3 Hobi;Hobi ke-1 : Musik
Hobi ke-2 : Bulutangkis
Hobi ke-3 : Gaming

Data Mahasiswa ke-3
NRP        : 5011241029
Nama       : Hibatullah
Jurusan    : Metalurgi
Umur    : 19
Masukkan 3 Hobi;Hobi ke-1 : Jalan
Hobi ke-2 : Game
Hobi ke-3 : Membaca
```

Dan akan menghasilkan Output:
```
===== DATA MAHASISWA =====

Mahasiswa  ke-1
NRP    : 5025241001
Nama   : Abdurrahman
Jurusan: Informatika
Umur   : 19
Hobi   :Renang, Kulineran, Bola, 
Mahasiswa  ke-2
NRP    : 5007241007
Nama   : Budian
Jurusan: Mesin
Umur   : 19
Hobi   :Musik, Bulutangkis, Gaming, 
Mahasiswa  ke-3
NRP    : 5011241029
Nama   : Hibatullah
Jurusan: Metalurgi
Umur   : 19
Hobi   :Jalan, Game, Membaca, 
```

Jadi pertama-pertama terdapat `struct` bernama "Mahasiswa" yang dimana struct tersebut menyimpan member yaitu; NRP, Nama, dan Jurusan sebagai sebuah `string`, umur sebagai `int`, dan hobi sebagai `array of string` sebanyak 3. Pada saat ingin mengakses `struct` Mahasiswa tadi kita harus memanggilnya dengan `Mahasiswa mhs[3];` dengan `mhs[3]` sebagai variabel yang akan dipakai untuk menyimpan dan mengambil data dari `struct`nya dan juga `[3]` mengindikasikan kita hanya bisa mengakses 3 kali dari `struct` tersebut. Untuk menyimpan data bisa dengan berikut `cin >> mhs[i].NRP;` yang dimana berarti kita akan memasukkan NRP ke dalam member `NRP ` dari `struct` Mahasiswa, dan untuk memanggilnya kurang lebih juga sama yaitu dengan `cout >> mhs[i].NRP;`. Kekurangan dari `struct` ini yaitu pertama dia terbatas, maksudnya adalah kita tidak bisa input data lebih dari angka yang kita inisiasikan misalnya tadi 3, kita tidak akan bisa input untuk yang ke-empat kalinya, kemudian yang kedua adalah `struct` ini mempunyai member yang bertipe data `string` yang dimana menyimpan kata, letak masalahnya adalah kita tidak bisa memasukkan dua kata seperti misalnya kita ingin memasukkan "Teknik Mesin" ke member `Jurusan`, yang ada malahan "Teknik" akan tersimpan di `Jurusan` dan "Mesin" akan tersimpan di `umur` yang dimana nanti terjadi eror karena `umur` bertipe data `int`.

<br>

Mungkin cukup untuk penjelasan saya kurang lebihnya mohon maaf dan terima kasih.
