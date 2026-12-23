# Changelog

[🇬🇧 English](CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇿 O'zbekcha](CHANGELOG.uz.md)

## 1.5.0 (2026-yil 23-dekabr)

##### YANGI IMKONIYATLAR:

* kubernetes: `uzc_kubernetes_cluster` dagi `enable_csi` CloudStack CSI drayverini o'rnatadi, shunda PersistentVolumeClaim'lar UzCloud blokli xotirasini oladi
* kubernetes: `node_disk_size_gb` UzCloud konsolidagi kabi nodalar diskining hajmini belgilaydi. U yoki `blockstorage_plan` ko'rsatiladi

##### YAXSHILANISHLAR:

* kubernetes: `ssh_key` siz yoki `auth_method = "password"` bilan klaster apply dan oldin rad etiladi: UzCloud Kubernetes nodalarini SSH kalit bilan yaratadi

##### ESKIRGAN:

* kubernetes: `uzc_kubernetes_cluster` dagi `auth_method`, `username` va `password` eskirgan va keyingi asosiy versiyalardan birida olib tashlanadi; o'rniga `ssh_key` dan foydalaning

## 1.4.2 (2026-yil 23-dekabr)

##### YAXSHILANISHLAR:

* kubernetes: `uzc_kubernetes_cluster` da `version` o'zgartirilsa, klaster UzCloud konsolidagi kabi joyida yangilanadi. Mintaqada bunday versiya bo'lmasa, xato mavjud versiyalarni sanab beradi
* kubernetes: `master_plan` va `worker_plan` joyida o'zgartiriladi
* kubernetes: hujjatlar va misollarda `kubernetes` va `helm` provayderlarini `kubeconfig` orqali ulash ko'rsatilgan

##### TUZATISHLAR:

* kubernetes: klaster yaratilgandan keyin `version` bo'sh qolar va keyingi plan o'zgarish ko'rsatar edi
* kubernetes: tarifni almashtirish endi UzCloud konsoli yuboradigan so'rovni, boshqaruv va ishchi nodalar tariflari bilan, yuboradi
* kubernetes: `custom_plan.memory` UzCloud kutganidek GB da ko'rsatiladi. 512 dan katta qiymat apply dan oldin rad etiladi, chunki u katta ehtimol bilan MB da
* kubernetes: "v" bilan yozilgan `version` (`v1.36.0`) apply dan oldin rad etiladi
* kubernetes: o'zgarishdan keyin `kubeconfig` qayta o'qiladi, chunki yangilanishdan so'ng UzCloud yangisini beradi
* kubernetes: `blockstorage_plan` o'zgartirilsa, endi klaster qayta yaratiladi

##### ESLATMALAR:

* kubernetes: UzCloud Kubernetes nodalarini SSH kalit (`ssh_key`) bilan yaratadi; `auth_method`, `username` va `password` endi yuborilmaydi

## 1.4.1 (2026-yil 23-dekabr)

##### YAXSHILANISHLAR:

* object storage: `storage_category` tavsifida kategoriyalar nomlangan: Hot uchun `ssd-storage`, Cold uchun `hdd-storage`

##### TUZATISHLAR:

* provider: belgilangan vaqt ichida javob olinmagan so'rov endi qayta yuboriladi. Avval bitta sekin javob uzoq davom etadigan amalni, masalan Kubernetes klasterini yaratishni, to'xtatib qo'yishi mumkin edi

## 1.4.0 (2026-yil 22-dekabr)

##### YANGI IMKONIYATLAR:

* object storage: **Yangi resurs:** `uzc_object_storage_bucket` obyektli xotira bucketlarini boshqaradi: versiyalash, object lock va ommaviy kirish
* object storage: **Yangi resurs:** `uzc_object_storage_key` S3 kirish kalitini yaratadi; UzCloud uning secret qismini faqat bir marta ko'rsatgani uchun Terraform uni state'da saqlaydi. Bucket misolida fayl shunday kalit bilan `hashicorp/aws` provayderi orqali yuklanadi

##### YAXSHILANISHLAR:

* provider: obyektli xotira kirish kalitlari `TF_LOG=DEBUG` logida yashiriladi

## 1.3.1 (2026-yil 21-dekabr)

##### YAXSHILANISHLAR:

* network: `uzc_static_nat` va `uzc_port_forwarding_rule`da `network` atributi paydo bo'ldi — virtual mashina joylashgan VPC quyi tarmog'i (tier); ko'rsatilmasa, u avtomatik aniqlanadi

##### TUZATISHLAR:

* network: VPC IP-manzilida `uzc_static_nat` «The network field is required», `uzc_port_forwarding_rule` esa «Network is required for VPC IP addresses» xatosi bilan yakunlanardi; endi virtual mashinaning quyi tarmog'i yuboriladi
* network: `uzc_port_forwarding_rule` va `uzc_firewall_rule` yaratilgan qoidani vaqt tugaguncha kutib, xato bilan yakunlanardi; endi ular qoidani topadi va ID'sini yozadi. Agar manzilda bunday qoida allaqachon bo'lsa, masalan oldingi apply'dan, xato import uchun ID'ni ko'rsatadi
* network: `destination_cidr_list`siz import qilingan `uzc_firewall_rule` qayta yaratishga rejalashtirilardi

## 1.3.0 (2026-yil 21-dekabr)

##### YANGI IMKONIYATLAR:

* vpn: **Yangi resurs:** `uzc_vpn_connection` VPC'ning VPN shlyuzini mijoz shlyuzi bilan ulaydi; misolda ikki mintaqadagi VPC'lar bog'langan

##### YAXSHILANISHLAR:

* vpn: `uzc_vpn_gateway`da `public_ip` atributi paydo bo'ldi — tunnelning boshqa tomonida ko'rsatiladigan manzil

##### TUZATISHLAR:

* vpn: `uzc_vpn_gateway` yaratilgan shlyuzni vaqt tugaguncha kutib, xato bilan yakunlanardi; endi u shlyuzni topadi va ID'sini yozadi. Agar oldingi apply VPC'da shlyuz qoldirgan bo'lsa, xato import uchun ID'ni ko'rsatadi
* provider: IPsec kalitlari (PSK) `TF_LOG=DEBUG` logida yashiriladi

##### ESLATMALAR:

* docs: «Versions and the Lock File» bo'limi versiyalarni `~>` orqali cheklash, `.terraform.lock.hcl`ni commit qilish va ongli ravishda yangilashni tavsiya qiladi; misollar `~> 1.2` dan foydalanadi

## 1.2.3 (2026-yil 27-noyabr)

##### ESLATMALAR:

* dns: UzCloud DNS xizmati ishlab chiqilmoqda, shuning uchun `uzc_dns_domain`, `uzc_dns_record` va `uzc_dns_domains` mavjud emas: ularni ishlatgan konfiguratsiya tekshiruv bosqichida tushuntirish bilan xato beradi. Ular keyingi relizlardan birida yoqiladi

## 1.2.2 (2026-yil 18-noyabr)

##### YAXSHILANISHLAR:

* network: `uzc_static_nat`ni o'chirish (static NAT o'chiriladi, manzil qoladi) va IP-manzil slug'i bo'yicha import qilish mumkin; holatni yangilashda static NAT yoqilganligi tekshiriladi
* compute: `uzc_virtual_machine`ning `default_network`i qayta yaratmasdan o'zgaradi: asosiy marshrut boshqa ulangan tarmoqqa ko'chiriladi
* provider: `TF_LOG=DEBUG` bilan API'ga barcha so'rovlar va javoblar logga yoziladi; parollar, kalitlar va kubeconfig yashiriladi
* loadbalancer: `uzc_load_balancer`ning bo'sh `rules` ro'yxati reja bosqichida rad etiladi

##### TUZATISHLAR:

* network: `uzc_ip_address` kvotadan qat'i nazar «Ip Address quota exceeded in your account» bilan to'xtardi: endi so'rov konsoldagi kabi bulut provayderi, hudud va loyihani yuboradi (yangi atributlar, provayder blokidan meros olinadi); `plan` ixtiyoriy bo'ldi
* loadbalancer: `ipaddress` bilan `uzc_load_balancer` «The selected ipaddress is invalid» bilan to'xtardi: endi manzilning o'zi yuboriladi, `ipaddress`da `uzc_ip_address` slug'i ko'rsatilganda ham
* compute: `custom_plan.storage` e'tiborga olinmas va ildiz disk disk tarifining hajmini olardi; endi u ildiz disk hajmini belgilaydi, `custom_plan` bilan `blockstorage_plan` kerak emas
* compute: shartli ifoda bilan berilgan `custom_plan` «Value Conversion Error» bilan to'xtardi
* compute: `terraform import`dan keyin reja VM'ni qayta yaratardi (UzCloud yaratishda beriladigan argumentlarni qaytarmaydi) yoki change-plan'da to'xtardi; endi birinchi apply bu argumentlarni qayta yaratmasdan yozib qo'yadi, to'lov davrini o'qiydi va hajm, parol hamda ishga tushirish skriptiga tegmaydi
* docs: `custom_plan.memory` MB emas, GB'da beriladi (256 dan oshmaydi)
* network: UzCloud VPC'ni qabul qilib, u paydo bo'lmasa, `uzc_vpc` amal taym-autini kutmasdan 5 daqiqadan keyin tushuntirish bilan to'xtaydi
* network: `description`siz `uzc_vpc` yana yaratiladi; tavsif sifatida nomi ishlatiladi

## 1.2.1 (2026-yil 4-noyabr)

##### YAXSHILANISHLAR:

* compute: `networks`da VPC quyi tarmog'i yonida umumiy tarmoqni, masalan Internet-TAS1.3ni ko'rsatish mumkin, VM shu tarmoqning ochiq manzilini to'g'ridan-to'g'ri oladi; `default_network` standart holatda `networks`dagi birinchi tarmoqqa teng, tarmoqlar bir nechta bo'lganda API uni talab qiladi
* compute: UzCloud `is_public = true` uchun ochiq IP bera olmasa, xato umumiy tarmoq variantini tavsiya qiladi

##### TUZATISHLAR:

* compute: VPC quyi tarmog'ida `is_public = true` bilan `uzc_virtual_machine` yaratish ochiq IPni 10 daqiqa kutar va VMni tainted deb belgilardi, garchi manzil berilgan bo'lsa ham: UzCloud uni faqat `ipaddresses`da qaytaradi. Endi API `public_ip` va `private_ip`ni bo'sh qoldirsa, ular `ipaddresses` va `networks`dan olinadi ([#1](https://github.com/Telecom-Cloud-UzCloud/terraform-provider-uzcloud/issues/1))
* compute: bunday VM o'chirilganda ochiq IP akkauntda qolib ketardi; endi `is_public` belgilangan bo'lsa, manzil har doim bo'shatiladi
* compute: kutishdan keyin ochiq IPsiz ishlayotgan VM endi tainted deb belgilanmaydi (shu sababli keyingi apply yangi VM yaratib, to'lov olardi); buning o'rniga ogohlantirish chiqadi, manzil esa keyingi yangilanishda olinadi

## 1.2.0 (2026-yil 23-oktabr)

##### YANGI IMKONIYATLAR:

* network: `uzc_network` VPC quyi tarmog'ini (tier) yaratadi: `type = "Vpc"` bilan `vpc`, `gateway` va `netmask`, `acl_id` esa shu VPC tarmoq ACL ro'yxatlaridan birini qo'llaydi (qayta yaratmasdan o'zgaradi)
* network: **Yangi resurs:** `uzc_network_acl_list`, VPC tarmoq ACL ro'yxati
* network: **Yangi resurs:** `uzc_network_acl_rule`, tarmoq ACL ro'yxatidagi qoida, qayta yaratmasdan o'zgaradi
* network: **Yangi resurs:** `uzc_vpc_static_route`, VPC statik marshruti
* kubernetes: `uzc_kubernetes_cluster` klasterning `kubeconfig`ini (maxfiy atribut) va API server manzili `endpoint`ni beradi, shuning uchun `kubernetes` va `helm` provayderlari shu ishga tushirishda yaratilgan klaster bilan ishlay oladi

##### YAXSHILANISHLAR:

* compute: `uzc_virtual_machine` yaratishdan oldin provayder `template`, `plan`, `blockstorage_plan`, `storage_category`, `networks` va `ssh_key`ni akkaunt kataloglari bilan solishtiradi va noma'lum slug haqida eng yaqin moslik hamda ruxsat etilgan qiymatlar ro'yxati bilan xabar beradi (`ubuntu-24-04` `ubuntu-2404`ni taklif qiladi), uni «Call to a member function getTable() on null» kabi ichki xatolar bilan javob beradigan API'ga yubormaydi
* compute: `server`, `template_type` va `os_family` belgilanmagan bo'lsa, konsoldagi kabi standart holatda `cloud-compute`, shablonning image turi va shablonning OT oilasiga teng bo'ladi
* compute: `network_type` `Isolated` bo'lib, `networks` bo'sh bo'lganda UzCloud yaratadigan tarmoq uchun yangi `network_plan` atributi; belgilanmagan bo'lsa, akkauntning asosiy tarmoq tarifi (yoki `isolated`) ishlatiladi
* network: `uzc_network`da `billing_cycle` atributi paydo bo'ldi; belgilanmagan bo'lsa, provayderning `billing_cycle`i, so'ng `hourly` olinadi
* compute: `network_type` belgilanmagan bo'lsa, `uzc_virtual_machine` konsoldagi kabi `networks`dagi tarmoq turini oladi; hujjatlashtirilgan qiymat endi `"Vpc"` (`"VPC"` hamon qabul qilinadi), `network_type = "Isolated"` bilan VPC quyi tarmog'i yoki `"Vpc"` bilan oddiy tarmoq yaratish so'rovidan oldin rad etiladi
* compute: `uzc_ssh_key`da `region` atributi paydo bo'ldi (belgilanmagan bo'lsa, provayderning `region`i olinadi), `project` va `region` holatni yangilash va import qilishda o'qiladi
* network: `uzc_vpc` VPC `Enabled` holatiga o'tishini kutadi, shunda undan keyin darhol quyi tarmoqlar qo'shish mumkin, va konsoldagi kabi `vr_plan` yuboradi
* kubernetes: `node_size`ni o'zgartirish `uzc_kubernetes_cluster`ni qayta yaratmasdan masshtablaydi, tarifni o'zgartirish so'rovi esa faqat tarif yoki to'lov davri o'zgarganda yuboriladi
* storage: `uzc_blockstorage`da yangi `size_gb` atributi; kattaroq qiymat diskni qayta yaratmasdan kattalashtiradi
* loadbalancer: `uzc_load_balancer_rule` virtual mashinalarini endi qayta yaratmasdan nafaqat qo'shish, balki olib tashlash ham mumkin
* dns: `uzc_dns_record` `ttl` va `content`ni qayta yaratmasdan o'zgartiradi, holatni yangilashda ularni o'qiydi va `{domain}/{type}/{name}` sifatida import qilinadi
* compute: UzCloud rad etadigan 20 belgidan uzun `uzc_ssh_key` nomi yaratish so'rovidan oldin rad etiladi
* network: `uzc_vpc`ni qayta nomlash yangi nomni ikki daqiqagacha kutadi: UzCloud uni so'rovni qabul qilgandan bir necha soniya o'tib qo'llaydi
* compute: `uzc_virtual_machine`ning `networks`idan tarmoqni olib tashlash uni VM'ni qayta yaratmasdan uzadi (`POST .../remove-network`)

##### TUZATISHLAR:

* provider: `cloud_provider` hujjatlarda yozilganidek provayder blokidan meros qilib olinadi; ilgari u barcha hisoblash resurslarida majburiy edi
* provider: «faqat bittasi» tekshiruvlari (`uzc_ip_address`dagi `network`/`vpc`, `plan`/`custom_plan`, `uzc_template` manbalari, Kubernetes tariflari) endi faqat apply'dan keyin ma'lum bo'ladigan qiymatni, masalan `network = uzc_network.this.slug`ni rad etmaydi
* docs: misollarda mavjud bo'lmagan shablon va tarif slug'lari (`ubuntu-22-04`, `box2cm2`) bor edi, `storage_category` va `blockstorage_plan` esa yo'q edi; endi oltita stsenariyning barchasi `terraform validate`dan o'tadi
* compute: `network_type = "Isolated"` va `networks`siz VM yaratish 422 «The network plan field is required» bilan to'xtardi
* network: `uzc_network` `billing_cycle` yubormasdi: shunda UzCloud 403 «Something went wrong» bilan javob berib, CloudStack identifikatorisiz tarmoq qoldirardi, uni qayta nomlash esa «missing parameter id» bilan to'xtardi; endi `billing_cycle` har doim yuboriladi
* network: `network_plan` belgilanmaganda `uzc_network` «The network plan field is required» bilan to'xtardi; endi akkauntning asosiy tarmoq tarifi (yoki `isolated`) ishlatiladi
* provider: `uzc_network`, `uzc_vpc` va `uzc_load_balancer` yaratishda API spetsifikatsiyasida ko'rsatilganidek `is_vm_snapshot` yuboriladi
* data sources: API qoida portlari yoki bayroqlarini satr ko'rinishida yuborganda `uzc_load_balancers` to'xtardi
* compute: `uzc_ssh_key` yaratish 500 `Attempt to read property "id" on null` bilan to'xtardi: API'ga kalit hududi kerak, endi u loyiha bilan birga yuboriladi
* network: `uzc_egress_firewall_rule` amal taym-auti tugaguncha kutardi: API yaratish javobida qoidani qaytarmaydi va maydonlarni `cidr` hamda `destcidr_list` deb nomlaydi; endi yangi qoida ro'yxatdan topiladi, son yoki null ko'rinishida keladigan portlar to'g'ri o'qiladi
* network: `uzc_vpc_acl_rule` yaratishda amal taym-auti tugaguncha kutardi (API id qaytarmaydi) va o'chirishda har doim to'xtardi; endi u yaratilgan ro'yxatni topadi va o'chiradi
* provider: o'chirilgan obyekt uchun CloudStack'ning 403 «entity does not exist» javobi «topilmadi» deb hisoblanadi, shuning uchun o'chirish va holatni yangilash undan to'xtamaydi
* loadbalancer: `uzc_load_balancer_rule`ni o'chirish har doim to'xtardi; endi qoida o'chiriladi
* dns: `uzc_dns_record`ni o'chirish har doim to'xtardi; endi yozuv o'chiriladi: provayder uni konsoldagi kabi domen qaytargan ko'rinishda yuboradi
* network: `uzc_network` yaratish «cannot unmarshal number into ... is_default of type bool» bilan to'xtardi: yaratish javobi tarmoq bayroqlarini son ko'rinishida yuboradi
* network: `uzc_network`ni qayta nomlash «cannot unmarshal array» bilan to'xtardi: javobda tarmoq yo'q, endi yangi nom qo'llanganda u qayta o'qiladi
* loadbalancer: mavjud load balancerga `uzc_load_balancer_rule` qo'shish 403 «Something went wrong» bilan javob berardi: endi konsoldagi kabi holat tekshiruvi sozlamalari va mashinalarning `ipaddress`i yuboriladi
* compute: bir nechta `networks`li VM «Provider produced inconsistent result» ko'rsatardi, chunki UzCloud ularni boshqa tartibda qaytaradi; endi konfiguratsiyadagi tartib saqlanadi
* network: oxirgi VM'dan keyin darhol `uzc_network`ni o'chirish UzCloud «You cannot delete the network while virtual machines are created using it» deb javob berguncha qayta uriniladi
* network: yangi quyi tarmoqdan keyin darhol so'ralgan `uzc_vpc_static_route`ni UzCloud qabul qiladi, lekin yaratmaydi; marshrut bir daqiqada paydo bo'lmasa, so'rov qayta yuboriladi

##### ESKIRGAN:

* network: `uzc_vpc_acl_rule` eskirgan: nomiga qaramay, u qoidani emas, tarmoq ACL ro'yxatini boshqaradi. `uzc_network_acl_list` (`rule_id` `acl_id`ga aylanadi) va `uzc_network_acl_rule`dan foydalaning

## 1.1.0 (2026-yil 16-oktabr)

##### YANGI:

* storage: **Yangi resurs:** `uzc_object_storage`, S3 bilan mos obyektli xotira (Ceph): yaratish, import, `size_gb` va `billing_cycle`ni joyida o'zgartirish, `s3_endpoint` eksporti
* kubernetes: `uzc_kubernetes_cluster` UzCloud konsolidagi kabi `master_plan`, `worker_plan`, `blockstorage_plan` va `cloud_provider_setup`ni qabul qiladi; `plan` ishlashda davom etadi va worker tarifi sifatida ishlatiladi
* provider: har qanday asinxron operatsiyani kutishni cheklovchi yangi `operation_timeout_minutes` sozlamasi (yoki `UZC_OPERATION_TIMEOUT`, standart 20)

##### YAXSHILANISHLAR:

* provider: har bir resurs UzCloud operatsiya natijasini tasdiqlashini kutadi (yaratilgan resurs o'qiladi, o'zgarish ko'rinadi, o'chirilgan resurs yo'qoladi) va `operation_timeout_minutes` o'tgach aniq xato bilan to'xtaydi; `uzc_virtual_machine` o'zining yaratish, o'zgartirish va o'chirish taymautlarini saqlaydi
* provider: API xatolari faqat «Validation errors» emas, balki UzCloud yuboradigan maydonlar bo'yicha validatsiya tafsilotlarini ham o'z ichiga oladi, masalan `[storage_category: The storage category field is required.]`
* storage: `uzc_vm_snapshot`, `uzc_blockstorage_snapshot`, `uzc_vm_backup` va `uzc_blockstorage_backup` standart holatda `hourly` billing davridan foydalanadi: foydalanishga qarab hisoblanadigan bu xizmatlar uchun API oylik va yillik davrlarni rad etadi
* storage: `uzc_blockstorage_attachment` disk ulangan (o'chirishda esa uzilgan) deb ko'rsatilguncha kutadi; disk snapshoti disk Ready bo'lguncha qayta yuboriladi; disk uzilishi tugaguncha uni o'chirish qayta urinib ko'riladi
* compute: ochiq IPni kutish 10 daqiqa bilan cheklangan va IP-manzillar kvotasi haqida maslahat bilan tugaydi; kutishi muvaffaqiyatsiz bo'lgan VM boshqaruvsiz ishlab qolish o'rniga state'da tainted sifatida saqlanadi
* compute: VMning zaxira nusxalash jadvali hali bekor qilinayotgan bo'lsa, VMni o'chirish qayta urinib ko'riladi
* network: `uzc_vpc`, `uzc_network`, `uzc_project` va `uzc_vpn_customer_gateway` nomini o'zgartirish resursni qayta o'qish orqali tekshiriladi
* tests: har bir resurs guruhi uchun acceptance testlar, barcha datasource'lar uchun bepul smoke test va akkauntning tariflari, bulutli provayderlari, regionlari hamda xom API javoblarini chiqaradigan razvedka testlari

##### TUZATISHLAR:

* compute: `uzc_virtual_machine`ni yaratish `offering`/`ipaddresses`da «Value Conversion Error» bilan to'xtardi
* compute: VM yaratish so'rovi konsol bilan mos keladi (`username`, bo'sh satrlar o'rniga `null`); nomini o'zgartirish `vm_label`ni yuboradi
* network: `uzc_vpc` prefiksli CIDRni rad etardi («The cidr field must be a valid IP address»); endi `10.0.0.0/16` ham, `10.0.0.0` ham qabul qilinadi
* network: provayder blokidan meros qilib olingan `region`, `project` va `billing_cycle` `uzc_vpc`, `uzc_network`, `uzc_ip_address` va `uzc_virtual_machine` yaratilgandan keyin noma'lum qolardi
* network: o'zgartirishga bo'sh javob `uzc_vpc`, `uzc_network` va `uzc_vpn_customer_gateway` slug'ini o'chirib yuborardi, keyin esa o'chirish buzilardi
* project: `uzc_project` yaratish 422 bilan to'xtardi (endi `icon` har doim yuboriladi, standart `cloud-15`, `status` esa 1/0 ko'rinishida); satr ko'rinishida kelgan status tahlil qilinadi; o'chirish `DELETE /projects/{slug}` orqali amalga oshiriladi
* provider: multipart so'rovlardagi mantiqiy maydonlar Laravel validatsiyasi talab qilganidek 1/0 ko'rinishida yuboriladi (u «true»/«false»ni rad etadi)
* provider: har qanday kutilmagan 4xx javob (400, 405, 409 va h.k.) xato hisoblanadi; ilgari u muvaffaqiyat deb hisoblanardi
* vpn: `uzc_vpn_customer_gateway` `dead_peer_detection`ni yuboradi (spetsifikatsiyadagi yozilish rad etilardi) va o'qishda `gateway`ni saqlaydi; `uzc_vpn_user` yaratilgandan keyin o'z slug'ini topadi
* storage: API `storage_category`ni qaytarmagani uchun `uzc_blockstorage` endi qayta yaratishni talab qilmaydi (u `storage_setting`dan o'qiladi); `uzc_blockstorage_attachment` yangilashda state'dan tushib qolmaydi
* data sources: `uzc_plans` va `uzc_account_balance` satr ko'rinishida yuborilgan sonlarni va bo'sh massiv ko'rinishida yuborilgan atributlarni qabul qiladi

##### DIQQAT:

* provider: `terraform destroy` endi bekor qilish so'rovi qabul qilingach darhol tugamaydi, balki resurslar haqiqatan o'chirilishini kutadi; o'chirish ko'proq vaqt oladi va `operation_timeout_minutes` o'tgach xato bilan to'xtaydi
* storage: snapshot va zaxira nusxalar endi standart holatda `hourly`dan foydalanadi; boshqa davr kerak bo'lsa, `billing_cycle`ni aniq belgilang
* api: provayderda tuzatib bo'lmaydigan UzCloud tomonidagi ma'lum muammolar: VM nomini o'zgartirish xato beradi (`chageLabel`), VPC nomini o'zgartirish qabul qilinadi, lekin qo'llanilmaydi, SSH-kalit qo'shish 500 qaytaradi, loyihani o'chirish rad etiladi («xizmatlari bor loyihalarni o'chirib bo'lmaydi»), test akkauntida Kubernetes yaratish «not configured properly» deb javob beradi

## 1.0.2 (2026-yil 4-sentabr)

##### YANGI:

* provider: Terraform Plugin Framework asosida qurilgan UzCloud Terraform provayderining birinchi relizi
* project: **Yangi resurs:** `uzc_project`
* project: **Yangi datasource:** `uzc_projects`
* project: **Yangi datasource:** `uzc_project`

* compute: **Yangi resurs:** `uzc_virtual_machine`
* compute: **Yangi resurs:** `uzc_ssh_key`
* compute: **Yangi resurs:** `uzc_template`
* compute: **Yangi resurs:** `uzc_iso`
* compute: **Yangi resurs:** `uzc_vm_snapshot`
* compute: **Yangi resurs:** `uzc_vm_snapshot_revert`
* compute: **Yangi resurs:** `uzc_vm_backup`
* compute: **Yangi resurs:** `uzc_affinity_group`
* compute: **Yangi datasource:** `uzc_ssh_keys`
* compute: **Yangi datasource:** `uzc_templates`
* compute: **Yangi datasource:** `uzc_account_templates`
* compute: **Yangi datasource:** `uzc_marketplace_apps`
* compute: **Yangi datasource:** `uzc_isos`
* compute: **Yangi datasource:** `uzc_vm_snapshots`
* compute: **Yangi datasource:** `uzc_affinity_groups`

* storage: **Yangi resurs:** `uzc_blockstorage`
* storage: **Yangi resurs:** `uzc_blockstorage_attachment`
* storage: **Yangi resurs:** `uzc_blockstorage_snapshot`
* storage: **Yangi resurs:** `uzc_blockstorage_snapshot_revert`
* storage: **Yangi resurs:** `uzc_blockstorage_backup`
* storage: **Yangi datasource:** `uzc_blockstorages`
* storage: **Yangi datasource:** `uzc_blockstorage`
* storage: **Yangi datasource:** `uzc_blockstorage_snapshots`

* network: **Yangi resurs:** `uzc_network`
* network: **Yangi resurs:** `uzc_vpc`
* network: **Yangi resurs:** `uzc_vpc_restart`
* network: **Yangi resurs:** `uzc_vpc_acl_rule`
* network: **Yangi resurs:** `uzc_virtual_router`
* network: **Yangi resurs:** `uzc_ip_address`
* network: **Yangi resurs:** `uzc_static_nat`
* network: **Yangi resurs:** `uzc_firewall_rule`
* network: **Yangi resurs:** `uzc_port_forwarding_rule`
* network: **Yangi resurs:** `uzc_egress_firewall_rule`
* network: **Yangi datasource:** `uzc_networks`
* network: **Yangi datasource:** `uzc_network`
* network: **Yangi datasource:** `uzc_vpcs`
* network: **Yangi datasource:** `uzc_ip_addresses`
* network: **Yangi datasource:** `uzc_network_categories`
* network: **Yangi datasource:** `uzc_virtual_routers`

* vpn: **Yangi resurs:** `uzc_remote_access_vpn`
* vpn: **Yangi resurs:** `uzc_vpn_gateway`
* vpn: **Yangi resurs:** `uzc_vpn_user`
* vpn: **Yangi resurs:** `uzc_vpn_customer_gateway`

* dns: **Yangi resurs:** `uzc_dns_domain`
* dns: **Yangi resurs:** `uzc_dns_record`
* dns: **Yangi datasource:** `uzc_dns_domains`

* loadbalancer: **Yangi resurs:** `uzc_load_balancer`
* loadbalancer: **Yangi resurs:** `uzc_load_balancer_rule`
* loadbalancer: **Yangi datasource:** `uzc_load_balancers`

* kubernetes: **Yangi resurs:** `uzc_kubernetes_cluster`
* kubernetes: **Yangi datasource:** `uzc_kubernetes_clusters`

* autoscale: **Yangi resurs:** `uzc_vm_autoscale`
* autoscale: **Yangi resurs:** `uzc_vm_autoscale_policy`
* autoscale: **Yangi resurs:** `uzc_vm_autoscale_condition`
* autoscale: **Yangi datasource:** `uzc_autoscales`

* monitoring: **Yangi datasource:** `uzc_monitoring_charts`
* provider: **Yangi datasource:** `uzc_regions`
* provider: **Yangi datasource:** `uzc_region`
* provider: **Yangi datasource:** `uzc_cloud_providers`
* provider: **Yangi datasource:** `uzc_plans`
* provider: **Yangi datasource:** `uzc_storage_categories`
* provider: **Yangi datasource:** `uzc_billing_cycles`
* provider: **Yangi datasource:** `uzc_account_balance`

##### YAXSHILANISHLAR:

* provider: `project`, `region`, `cloud_provider` va `billing_cycle` provayder blokida bir marta o'rnatilishi va mos atributni o'zida belgilamagan har qanday resurs tomonidan meros qilib olinishi mumkin
* provider: billing cancel-request orqali asinxron o'chirish (`uzc_project`, `uzc_network`, `uzc_vpc` va boshqa ko'pchilik billing qilinadigan xizmatlar) har bir resurs uchun alohida hujjatlashtirilgan: `terraform destroy` resurs haqiqatan o'chirilganidan emas, cancel-request qabul qilingandan so'ng darhol muvaffaqiyatli yakunlanadi
* compute: `uzc_virtual_machine`ni o'chirish, ko'pchilik boshqa resurslardan farqli o'laroq, VM haqiqatan yo'q qilinganini tasdiqlagunga qadar kutadi (polling)
* network: o'chirish endpointi bo'lmagan qoida-resurslar (`uzc_static_nat`, `uzc_vpc_acl_rule`, `uzc_load_balancer_rule`, `uzc_dns_record`) `destroy`da state bilan sekin-asta muvofiqsizlashish o'rniga aniq xato bilan to'xtaydi
* docs: har bir resurs va datasource uchun havola hujjatlar `tfplugindocs` orqali generatsiya qilinadi, jumladan `examples/01-minimal-vm`dan `examples/06-full-project-stack`gacha bo'lgan ishga tushirishga tayyor end-to-end stsenariylar
* docs: README ingliz, rus va o'zbek tillarida mavjud (`README.md` / `README.ru.md` / `README.uz.md`)

##### DIQQAT:

* kubernetes: UzCloud API hozircha klaster kubeconfig'ini olish uchun endpoint taqdim etmaydi; `uzc_kubernetes_cluster` klaster yarata oladi, lekin uni bir xil ishga tushirishda `kubernetes`/`helm` provayderiga topshira olmaydi
