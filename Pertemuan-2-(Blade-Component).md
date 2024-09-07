## Apa itu Laravel Blade Components?
Laravel Blade Components adalah salah satu fitur dari Blade templating engine yang dimiliki laravel, dimana dengan component kita dapat membuat kode template yang reusable, lebih mudah di maintain, dan dengan Blade Component, kita dapat membuat komponen UI yang bisa digunakan berulang kali di berbagai bagian aplikasi/web.

Ada dua jenis Blade Component di Laravel:
1. Class-based Components
2. Anonymous Components

## Class-based Components
**Class-based components** memungkinkan kita untuk membuat komponen dengan logic PHP di backend. Komponen ini terdiri dari dua bagian:
* Sebuah class PHP di dalam `app/view/Components`
* Sebuah template Blade di `resources/views/components`

### Membuat Class-based Component
untuk membuat class-based component, jalankan perintah:
```bash
php artisan make:component {nama komponen}
```
contoh:
```bash
php artisan make:component Button
```
Ini akan membuat dua file:
* **Class File:** `app/View/Components/Button.php`
* **Blade File:** `resources/views/components/button.blade.php`

Kita juga dapat membuat komponen dengan subdirectory:
```bash
php artisan make:component {Nama Folder}/{Nama komponen}
```
Contoh:
```bash
php artisan make:component Forms/Input
```
Ini akan membuat komponen Input di:
* **Class File:** `app/View/Components/Forms`
* **Blade File:** `resources/views/components/forms`

### Menampilkan Komponen
Untuk menampilkan komponen, kita bisa menggunakan Blade component tag dalam salah satu file blade yang telah kita buat. Tag Blade Component dimulai dengan string `x-` lalu diikuti dengan nama komponen dengan struktur penulisan `kebab case`

Contoh:
```php
<x-alert/>

<x-user-profile/>
```

Jika komponennya berada didalam subfolder seperti komponen Input yang telah kita buat diatas, kita bisa menggunakan `.` (titik) sebagai indikatornya. 

Contoh, anggap ada komponen yang berada pada `app/View/Components/Inputs/Button.php`, maka kita bisa menampilkannya dengan command:
```php
<x-inputs.button/>
```

### Passing Data to Components
Laravel menyediakan beberapa cara untuk mengirim data ke Blade components. Ini memungkinkan Anda untuk memanfaatkan data dinamis saat membuat komponen.

### 1. Passing Data sebagai Atribut
Data dapat dikirim ke komponen sebagai atribut langsung saat Kita menggunakan komponen di view. Properti yang Anda tentukan dalam class component akan ototmatis diisi dengan data yang dikirim.

Contoh:
**Class-based Component:** `Alert.php`
```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Alert extends Component
{
    public $type;
    public $message;

    public function __construct($type, $message)
    {
        $this->type = $type;
        $this->message = $message;
    }

    public function render()
    {
        return view('components.alert');
    }
}

```
**Blade View:** `alert.blade.php`
```blade
<div class="alert alert-{{ $type }}">
    {{ $message }}
</div>
```
**Penggunaan di View**

Saat menggunakan komponen di dalam view, Kita dapat mengirim data melalui atribut:
```blade
<x-alert type="success" message="Your action was successful!" />
<x-alert type="danger" message="Something went wrong!" />
```

### 2. Passing Data dengan Slot
Selain atribut, Blade Components juga mendukung pengiriman data melalui **Slots.** Slots memungkinkan Kita menempatkan konten HTML atau teks diantara tag pembuka dan penutup komponen

**Contoh:**

**Blade View:** `alert.blade.php`
```blade
<div class="alert alert-{{ $type }}">
    {{ $slot }}
</div>
```
**Penggunaan di View**
```blade
<x-alert type="warning">
    <strong>Warning:</strong> Please check your input!
</x-alert>
```
Dalam contoh ini, konten yang dimasukkan antara tag `<x-alert>` dan `</x-alert>` akan ditempatkan dalam `$slot`.
### 3. Default Slot Content
Anda juga dapat memberikan konten default untuk slot dalam komponen. Jika tidak ada konten yang dikirimkan ke slot, Konten default akan digunakan.

**Blade View:** `alert.blade.php`
```blade
<div class="alert alert-{{ $type }}">
    {{ $slot ?? 'Default alert message.' }}
</div>
```
**Penggunaan di View**
```blade
<x-alert type="info" />
```
Pada contoh ini, karena tidak ada konten yang diberikan untuk slot, maka pesan default `'Default alert message.'` akan ditampilkan.

### Data Binding Otomatis pada Class-based Components
Laravel juga mendukung data binding otomatis untuk properti di dalam class-based components. Jika atribut yang diberikan cocok dengan properti pada class component, Laravel akan otomatis mengirimkan data ke properti tersebut tanpa perlu mendefinisikannya dalam `__construct`.

**Contoh:**

**Class-based Component:** `Button.php`
```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Button extends Component
{
    public $type = 'primary'; // Nilai default
    public $label;

    public function render()
    {
        return view('components.button');
    }
}
```
**Blade View:** `button.blade.php`
```blade
<button class="btn btn-{{ $type }}">
    {{ $label }}
</button>
```
**Penggunaan di View**
```blade
<x-button type="success" label="Save" />
<x-button label="Delete" />
```
Dalam contoh di atas:
* Atribut `type` dan `label` akan secara otomatis di-bind ke properti `type` dan `label` pada class `Button`.
* Jika `type` tidak diberikan, nilai default `primary` akan digunakan

### Menggunakan Data Array atau Object
Anda juga bisa mengirimkan data lebih kompleks seperti array atau objek ke Blade component.

**Contoh:**

**Class-based Component:** `UserCard.php`
```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class UserCard extends Component
{
    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }

    public function render()
    {
        return view('components.user-card');
    }
}
```
**Blade View:** `user-card.blade.php
```blade
<div class="user-card">
    <h2>{{ $user->name }}</h2>
    <p>{{ $user->email }}</p>
</div>
```
**Penggunaan di view**
```blade
<x-user-card :user="$user" />
```
> Note: Perhatikan penggunaan tanda `:` untuk mengirimkan objek `$user` ke komponen.

### Default and Merged Attributes
Laravel Blade Components mendukung **default** dan **merged attributes,** yang memungkinkan Anda menetapkan atribut default yang bisa ditambahkan atau diganti saat menggunakan komponen.

**Contoh:**

**Blade View:** `button.blade.php`
```blade
<button {{ $attributes->merge(['class' => 'btn btn-primary']) }}>
    {{ $slot }}
</button>
```
Dengan ini, Kita dapat menimpa class default atau menambahkan atribut baru:
```blade
<x-button class="btn-success">Save Changes</x-button>
<x-button class="btn-danger">Delete</x-button>
```
* Tombol pertama akan menggunakan class `btn-success`, menggantikan class default `btn-primary`.
* Tombol kedua akan menggunakan class `btn-danger`.

### Menambahkan Atribut Dinamis
Kita juga bisa menambahkan atribut lain saat menggunakan komponen:
```blade
<x-button type="submit" class="btn-success">Submit</x-button>
<x-button type="button" class="btn-danger">Delete</x-button>
```
### Kelebihan Class-Based Components
* Support properti dan method PHP
* Cocok Untuk Komponen yang memerlukan logic kompleks

## Anonymous Components
**Anonymous components** adalah komponen yang tidak memerlukan class PHP terpisah. Mereka hanya terdiri dari file Blade dan cocok untuk komponen yang lebih sederhana.

### Cara Membuat Anonymous Component
Untuk membuat anonymous component, Kita cuup buat file Blade di dalam folder `resources/views/components`. Tidak perlu membuat file PHP di `app.View/Components`.

atau kita bisa menggunakan command:
```bash
php artisan make:components {nama components} --view
```
contoh:
```bash
php artisan make:components Alert --view
```
Ini akan membuat komponen Alert di:
* **Blade File:** `resources/views/components`

**Contoh:**

**Blade View:** `alert.blade.php`
```blade
<div class="alert alert-{{ $type }}">
    {{ $slot }}
</div>
```
**Penggunaan:**

Anonymous components digunakan di view seperti ini:
```blade
<x-alert type="danger">
    This is a danger alert!
</x-alert>

<x-alert type="success">
    This is a success alert!
</x-alert>
```

### Passing Data ke Anonymous Components
Anonymous components tidak memiliki file class PHP, jadi data dikirimkan langsung melalui atribut yang tersedia di Blade file.

**Contoh:**

**Blade View:** `button.blade.php`
```blade
<button class="btn btn-{{ $type }}">
    {{ $slot }}
</button>
```
**Penggunaan di View**
```blade
<x-button type="primary">Save Changes</x-button>
<x-button type="danger">Delete</x-button>
```
Dalam contoh ini, data type dikirim sebagai atribut dan dapat diakses langsung di file Blade. `{{ $slot }}` digunakan untuk konten yang disertakan di dalam tag `<x-button>`.

### Keuntungan Anonymous Class
* Lebih cepat dibuat karena tidak memerlukan file class.
* Cocok untuk komponen yang hanya memerlukan HTML atau sedikit logic Blade

## Perbandingan Class-based Components dan Anonymous Components

| Fitur                     | Anonymous Components                          | Class-based Components                          |
|---------------------------|-----------------------------------------------|------------------------------------------------|
| **Definisi**              | Hanya file view Blade, tanpa class PHP         | Memiliki class PHP yang terhubung               |
| **Kompleksitas**          | Simpel, cocok untuk komponen sederhana         | Cocok untuk komponen dengan logika kompleks     |
| **Kecepatan Pembuatan**   | Lebih cepat karena hanya membuat file view     | Perlu membuat file class dan view               |
| **Properti dan Metode**   | Tidak mendukung properti atau metode PHP       | Mendukung properti, constructor, dan metode     |
| **Penggunaan**            | `<x-alert type="info">...</x-alert>`           | `<x-button label="Click Me" />`                 |
