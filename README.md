# Git ve Java Temelleri — Uygulama Ödevi

Bu projede Git ve Java temelleri uçtan uca uygulanmıştır.

## Kullanılan ortam

- Git 2.54.0
- Java/Javac 21.0.10 LTS
- Ana dal: `main`

## Uygulanan adımlar

1. Proje dizini, `test.txt` ve `README.md` oluşturuldu.
2. Git reposu başlatıldı. Yalnızca `README.md` staging alanına alındığında `test.txt` dosyasının `untracked` olduğu doğrulandı.
3. İlk commit oluşturuldu ve mesajı `git commit --amend` ile `retrival first message` olarak düzeltildi.
4. Yerel repo GitHub reposuna `origin` adıyla bağlandı ve `main` dalı pushlandı.
5. `Main.java` oluşturuldu, `javac Main.java` ile derlendi ve `java Main` ile çalıştırıldı.
6. `.gitignore` dosyasına `*.class` eklendi. `Main.class` dosyasının Git tarafından yok sayıldığı doğrulandı.
7. `gundemYazdir` metodu eklendi, test edildi ve commitlendi.
8. Geçici bir değişiklik `git checkout -- .` ile geri alındı.
9. Gereksiz özellik commitlendikten sonra `git reset --hard HEAD~1` ile commit ve değişiklik geçmişten kaldırıldı.
10. Yarım kalan geliştirme `git stash push` ile saklandı.
11. İki acil düzeltme commit'i oluşturuldu ve interaktif rebase/squash ile tek commit haline getirildi.
12. `git graph` global alias'ı tanımlandı.
13. Stash geri alındı, yarım kalan metot tamamlandı, kod test edildi ve son commit oluşturuldu.

## Program çıktısı

```text
Hello, World!
Java ve Git ogrenmeye devam ediyoruz!
Acil Hata Duzeltildi - Parca 1 ve Parca 2
Stashten alinan yarim kalan is tamamlandi!
```

## Araştırma Görevi 1 — Dizin ve dosya arasındaki fark

Dosya, işletim sisteminde veri veya program içeriğini saklayan isimlendirilmiş bir birimdir. Dizin veya klasör ise dosyaları ve başka dizinleri hiyerarşik biçimde düzenleyen bir kapsayıcıdır. Dosya içerik taşırken dizin, içeriklerin konumunu ve organizasyonunu sağlar.

## Araştırma Görevi 2 — Git kavramları

### Local Repository

Local repository, projenin bilgisayardaki Git deposudur. Çalışma dosyalarının yanında commit geçmişini, dalları ve etiketleri `.git` dizininde saklar. İnternet bağlantısı olmadan commit, branch, diff ve log işlemleri yapılabilir.

### Staging Area

Staging area, bir sonraki commit'e hangi değişikliklerin gireceğini belirleyen hazırlık alanıdır. `git add` değişiklikleri staging alanına alır; `git commit` yalnızca burada hazırlanmış sürümü kaydeder.

### Git protokol mü, versiyon kontrol sistemi mi?

Git, dağıtık bir versiyon kontrol sistemidir. Depolar arasında veri aktarırken HTTPS, SSH ve Git'in kendi aktarım protokolü gibi protokolleri kullanabilir; ancak Git'in kendisi yalnızca bir protokol değildir.

## Araştırma Görevi 3 — Java `main` metodu

```java
public static void main(String[] args)
```

- `public`: JVM'in metoda sınıf dışından erişebilmesini sağlar.
- `static`: Nesne oluşturmadan metodun sınıf üzerinden çağrılmasını sağlar.
- `void`: Metodun değer döndürmediğini belirtir.
- `main`: JVM'in uygulama başlangıç noktası olarak aradığı metot adıdır.
- `String[] args`: Komut satırı argümanlarını metin dizisi olarak alır.

## Araştırma Görevi 4 — Derleme

Derleme, kaynak kodun çalıştırılabilecek başka bir temsile çevrilmesidir. `javac`, `.java` kaynak dosyasını JVM bytecode'u içeren `.class` dosyasına çevirir.

- `.java`: İnsan tarafından okunup düzenlenen kaynak kod dosyasıdır.
- `.class`: Java Virtual Machine tarafından yüklenip çalıştırılan derlenmiş bytecode dosyasıdır.

## Önemli Git komutları

```bash
git status
git add .
git commit -m "mesaj"
git commit --amend
git checkout -- .
git reset --hard HEAD~1
git stash push -m "aciklama"
git stash list
git stash pop
git rebase -i HEAD~2
git graph
git push
```
