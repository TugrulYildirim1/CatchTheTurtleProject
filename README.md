🐢 Catch The Turtle

Catch The Turtle, Python programlama dili ve turtle grafik kütüphanesi kullanılarak geliştirilmiş, oyuncunun belirli bir süre içerisinde ekranda rastgele ortaya çıkan kaplumbağalara tıklayarak mümkün olan en yüksek skoru elde etmeye çalıştığı basit bir refleks oyunudur.

Bu proje, Python programlama temellerini, olay tabanlı programlama mantığını ve zamanlayıcı kullanımını uygulamalı olarak öğrenmek amacıyla geliştirilmiştir.

📌 Proje Hakkında

Oyunda ekranda farklı konumlarda birden fazla kaplumbağa nesnesi bulunmaktadır. Ancak aynı anda yalnızca bir kaplumbağa görünür.

Kaplumbağalar belirli zaman aralıklarıyla rastgele seçilerek ekranda gösterilir. Oyuncu görünür olan kaplumbağaya tıkladığında skoru artar.

Oyuncunun belirlenen süre içerisinde mümkün olduğunca fazla kaplumbağaya tıklaması hedeflenmektedir.

Süre sona erdiğinde oyun otomatik olarak durur ve ekranda Game Over! mesajı görüntülenir.

🎮 Oyun Mantığı

Oyunun çalışma süreci aşağıdaki gibidir:

Oyun başlatılır.
Skor değeri 0 olarak ayarlanır.
Kaplumbağa nesneleri belirlenen koordinatlarda oluşturulur.
Tüm kaplumbağalar başlangıçta gizlenir.
Listeden rastgele bir kaplumbağa seçilir ve ekranda gösterilir.
Oyuncu kaplumbağaya tıkladığında skor 1 artar.
Kaplumbağalar belirli aralıklarla rastgele değiştirilir.
Geri sayım devam eder.
Süre 0 olduğunda oyun sona erer.
Tüm kaplumbağalar gizlenir ve Game Over! mesajı gösterilir.
✨ Özellikler
🐢 Rastgele kaplumbağa gösterme sistemi
🎯 Fare tıklaması ile skor kazanma
📊 Anlık skor gösterimi
⏳ Geri sayım sistemi
🎲 Rastgele seçim mekanizması
🖱️ Olay tabanlı kullanıcı etkileşimi
🔄 Zamanlayıcı kullanımı
🛑 Süre sonunda oyunun otomatik olarak durması
🖥️ Basit ve kullanıcı dostu grafiksel arayüz
📦 Harici kütüphane gerektirmemesi
🛠️ Kullanılan Teknolojiler
Teknoloji	Kullanım Amacı
Python	Uygulamanın geliştirilmesi
Turtle	Grafiksel arayüz ve oyun nesnelerinin oluşturulması
Random	Rastgele kaplumbağa seçimi

⚙️ Gereksinimler

Projeyi çalıştırmak için bilgisayarınızda Python'un yüklü olması gerekmektedir.

Python sürümünü kontrol etmek için terminal veya komut satırında aşağıdaki komutu kullanabilirsiniz:

python --version

Proje, Python ile birlikte gelen turtle ve random kütüphanelerini kullandığı için herhangi bir ek paket kurulmasına gerek yoktur.

▶️ Projeyi Çalıştırma
1. Projeyi bilgisayarınıza indirin

Git kullanıyorsanız:

git clone <repository-url>
2. Proje klasörüne gidin
cd Catch-The-Turtle
3. Uygulamayı çalıştırın
python main.py

Alternatif olarak main.py dosyasını aşağıdaki geliştirme ortamlarından birinde çalıştırabilirsiniz:

Visual Studio Code
PyCharm
IDLE
🧠 Kodun Çalışma Mantığı
🐢 Kaplumbağa Listesi

Oluşturulan tüm kaplumbağa nesneleri bir liste içerisinde saklanmaktadır.

turtle_list = []

Bu liste sayesinde kaplumbağalar daha sonra kolayca gösterilebilir, gizlenebilir veya rastgele seçilebilir.

🎯 Kaplumbağa Oluşturma

Her kaplumbağa make_turtle() fonksiyonu kullanılarak oluşturulmaktadır.

def make_turtle(x, y):
    t = turtle.Turtle()
    t.penup()
    t.shape("turtle")
    t.shapesize(2, 2)
    t.color("dark green")
    t.goto(x * grid_size, y * grid_size)
    turtle_list.append(t)

Her kaplumbağa belirlenen koordinatlara yerleştirilir ve daha sonra kullanılmak üzere turtle_list içerisine eklenir.

🖱️ Tıklama ve Skor Sistemi

Her kaplumbağaya bir tıklama olayı atanmıştır.

t.onclick(handle_click)

Oyuncu kaplumbağaya tıkladığında çalışan fonksiyon:

def handle_click(x, y):
    global score
    score += 1

Her başarılı tıklamada skor değeri 1 artırılır ve ekrandaki skor bilgisi güncellenir.

🎲 Rastgele Kaplumbağa Gösterme

Oyundaki tüm kaplumbağalar önce gizlenir.

hide_turtles()

Daha sonra kaplumbağa listesinden rastgele bir nesne seçilir.

random.choice(turtle_list).showturtle()

Bu işlem belirli zaman aralıklarıyla tekrarlanır.

screen.ontimer(show_turtles_randomly, 500)

Bu sayede oyun sırasında kaplumbağalar sürekli olarak rastgele konumlarda görünür.

⏳ Geri Sayım Sistemi

Oyun başlangıcında geri sayım fonksiyonu çağrılır.

countdown(10)

Geri sayım her saniye bir azaltılır.

screen.ontimer(lambda: countdown(time - 1), 1000)

Süre sıfıra ulaştığında oyun sona erer.

game_over = True

Ardından tüm kaplumbağalar gizlenir ve ekrana oyun sonu mesajı yazdırılır.

hide_turtles()
countdown_turtle.write(
    arg="Game Over!",
    move=False,
    align="center",
    font=FONT
)
🔧 Oyun Ayarları

Kod içerisindeki bazı değerler değiştirilerek oyun kişiselleştirilebilir.

Oyun Süresi

Varsayılan oyun süresi:

countdown(10)

Örneğin oyun süresini 30 saniye yapmak için:

countdown(30)
Kaplumbağa Değişim Hızı

Kaplumbağanın değişim süresi milisaniye cinsinden belirlenmektedir.

screen.ontimer(show_turtles_randomly, 500)

Daha hızlı bir oyun için bu değer azaltılabilir.

Örneğin:

screen.ontimer(show_turtles_randomly, 250)

Bu durumda kaplumbağalar daha hızlı değişecektir.

Kaplumbağa Konumları

Kaplumbağaların oluşturulacağı koordinatlar aşağıdaki listelerde belirlenmektedir.

x_coordinates = [-20, -10, 0, 10, 20]
y_coordinates = [20, 10, 0, -10]

Bu değerler değiştirilerek oyun alanı genişletilebilir veya kaplumbağaların konumları değiştirilebilir.
