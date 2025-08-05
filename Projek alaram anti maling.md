 **Smart Home Anti-Theft System with Ultrasonic Sensor, ESP32, and Python**



Komponen yang Dibutuhkan:

ESP32

Sensor Ultrasonik (HC-SR04)

Buzzer

LED

Layar OLED (SSD1306)

Breadboard dan Kabel Jumper

Sumber Daya Untuk Colokan ESP32



Pemasangan Komponen:

Sensor Ultrasonik (HC-SR04)

VCC ke 5V di ESP32

GND ke GND di ESP32

Trig ke GPIO 5 di ESP32

Echo ke GPIO 18 di ESP32



Buzzer

Pin positif ke GPIO 19 di ESP32

Pin negatif ke GND di ESP32



LED

Anoda (kaki panjang) ke GPIO 23 di ESP32 melalui resistor pembatas arus (220 ohm)

Katoda (kaki pendek) ke GND di ESP32



Layar OLED (SSD1306)

VCC ke 5V di ESP32

GND ke GND di ESP32

SCL ke GPIO 22 di ESP32

SDA ke GPIO 23 di ESP32



2\. Langkahnya:

1\. Instal Adafruit GFX Library dan Adafruit SSD1306 library untuk layar OLED.

2\. Instal NewPing library untuk sensor ultrasonik.



3\. Masukkan kode ini





ke script



\#include <Wire.h>

\#include <Adafruit\_GFX.h> // Library untuk grafis di OLED

\#include <Adafruit\_SSD1306.h> // Library untuk OLED SSD1306

\#include <NewPing.h> // Library untuk sensor ultrasonik



// Pengaturan OLED

\#define SCREEN\_WIDTH 128 // Lebar layar OLED dalam piksel

\#define SCREEN\_HEIGHT 64 // Tinggi layar OLED dalam piksel

\#define OLED\_RESET -1 // Pin reset OLED tidak digunakan dengan SSD1306



Adafruit\_SSD1306 display(SCREEN\_WIDTH, SCREEN\_HEIGHT, \&Wire, OLED\_RESET);



// Pin sensor ultrasonik

\#define TRIG\_PIN 5 // Pin trigger sensor ultrasonik

\#define ECHO\_PIN 18 // Pin echo sensor ultrasonik

\#define MAX\_DISTANCE 400 // Jarak maksimum yang ingin diukur (dalam sentimeter)

NewPing sonar(TRIG\_PIN, ECHO\_PIN, MAX\_DISTANCE);



// Pin buzzer dan LED

\#define BUZZER\_PIN 19 // Pin untuk buzzer

\#define LED\_PIN 23 // Pin untuk LED



void setup() {

&nbsp; // Inisialisasi komunikasi serial untuk debugging

&nbsp; Serial.begin(115200);



&nbsp; // Inisialisasi OLED dengan alamat I2C default (0x3C untuk OLED SSD1306)

&nbsp; if (!display.begin(SSD1306\_SWITCHCAPVCC, 0x3C)) {

&nbsp;   Serial.println(F("SSD1306 allocation failed"));

&nbsp;   for (;;); // Hentikan program jika gagal menginisialisasi OLED

&nbsp; }



&nbsp; // Menampilkan pesan awal di OLED dan Serial Monitor

&nbsp; display.clearDisplay(); // Bersihkan layar OLED

&nbsp; display.setTextSize(1); // Ukuran teks 1

&nbsp; display.setTextColor(SSD1306\_WHITE); // Warna teks putih

&nbsp; display.setCursor(0, 0); // Posisi kursor di (0, 0)

&nbsp; display.println("Alarm Pencuri"); // Teks "Alarm Pencuri"

&nbsp; display.display(); // Tampilkan teks di OLED

&nbsp; Serial.println("Alarm Pencuri"); // Tampilkan teks di Serial Monitor



&nbsp; // Inisialisasi pin untuk buzzer dan LED

&nbsp; pinMode(BUZZER\_PIN, OUTPUT); // Pin buzzer sebagai output

&nbsp; pinMode(LED\_PIN, OUTPUT); // Pin LED sebagai output



&nbsp; // Inisialisasi pin untuk sensor ultrasonik

&nbsp; pinMode(TRIG\_PIN, OUTPUT); // Pin trigger sebagai output

&nbsp; pinMode(ECHO\_PIN, INPUT); // Pin echo sebagai input

}



void loop() {

&nbsp; // Mengambil jarak dari sensor ultrasonik

&nbsp; unsigned int distance = sonar.ping\_cm();



&nbsp; // Menampilkan jarak di serial monitor untuk debugging

&nbsp; Serial.print("JARAK ");

&nbsp; Serial.print(distance);

&nbsp; Serial.println(" CM DI DEPAN");



&nbsp; // String untuk menampilkan jarak di OLED

&nbsp; String distanceText = "JARAK " + String(distance) + " CM DI DEPAN";



&nbsp; // Mengecek jika jarak kurang dari ambang batas (menandakan adanya gerakan)

&nbsp; if (distance > 0 \&\& distance < 50) { // Sesuaikan ambang batas sesuai kebutuhan

&nbsp;   // Menyalakan buzzer dan LED sebagai peringatan

&nbsp;   tone(BUZZER\_PIN, 1000); // Bunyi buzzer dengan frekuensi 1000 Hz

&nbsp;   digitalWrite(LED\_PIN, HIGH); // Nyalakan LED



&nbsp;   // Menampilkan pesan peringatan di OLED dan Serial Monitor

&nbsp;   display.clearDisplay(); // Bersihkan layar OLED

&nbsp;   display.setTextSize(1); // Ukuran teks 1

&nbsp;   display.setTextColor(SSD1306\_WHITE); // Warna teks putih

&nbsp;   display.setCursor(0, 0); // Posisi kursor di (0, 0)

&nbsp;   display.println("AWAS"); // Teks "AWAS"

&nbsp;   display.println("ADA PENCURI!"); // Teks "ADA PENCURI!"

&nbsp;   display.println(distanceText); // Tampilkan jarak

&nbsp;   display.display(); // Tampilkan teks di OLED

&nbsp;   Serial.println("AWAS: PENCURI!"); // Tampilkan teks di Serial Monitor

&nbsp; } else {

&nbsp;   // Mematikan buzzer dan LED karena tidak ada peringatan

&nbsp;   noTone(BUZZER\_PIN); // Matikan bunyi buzzer

&nbsp;   digitalWrite(LED\_PIN, LOW); // Matikan LED



&nbsp;   // Menampilkan status normal di OLED dan Serial Monitor

&nbsp;   display.clearDisplay(); // Bersihkan layar OLED

&nbsp;   display.setTextSize(1); // Ukuran teks 1

&nbsp;   display.setTextColor(SSD1306\_WHITE); // Warna teks putih

&nbsp;   display.setCursor(0, 0); // Posisi kursor di (0, 0)

&nbsp;   display.println("AMAN"); // Teks "AMAN"

&nbsp;   display.println("TERKENDALI"); // Teks "TERKENDALI"

&nbsp;   display.println(distanceText); // Tampilkan jarak

&nbsp;   display.display(); // Tampilkan teks di OLED

&nbsp;   Serial.println("AMAN"); // Tampilkan teks di Serial Monitor

&nbsp; }



&nbsp; // Tunggu sebelum mengambil pengukuran berikutnya

&nbsp; delay(500); // Delay 500 milidetik

}



