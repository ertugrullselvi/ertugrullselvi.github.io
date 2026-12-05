---
title: "Kodo: Taşınabilir Robot Kol (3-DOF)"
date: 2026-11-08
summary: "Kompakt, kapaklı gövdeye sahip ve aşamalı yazılım altyapısına açık modüler 3-DOF robotik kol projesi."
tags: ["Kodo", "Robotik", "CAD", "Arduino", "ROS2", "Python"]
categories: ["Projeler"]
pinned: true
---

## Gelişim Günlüğü (Devlogs)

Projenin adım adım üretim ve geliştirme süreçlerini anlatan devlog yazıları:

- 📖 [**Devlog #01: Fikir, Tasarım ve İlk Montaj**]({{< relref "devlog/kodo-devlog-01.md" >}})
- ⌛ **Devlog #02: İlk Hareket ve İlk Yazılım** *(Yakında)*

---

## Proje Genel Bakışı

**Kodo**, masaüstü boyutta, tamamen taşınabilir ve modüler bir mimariyle geliştirilmiş **3-DOF (Serbestlik Dereceli)** bir robotik kol platformudur. Projenin temel amacı; sabit atölye bağımlılığını ortadan kaldırarak kompakt ve kapaklı tasarımı sayesinde istenilen her yerde robotik yazılım, kinematik ve yapay zeka algoritmaları üzerinde çalışmaya olanak tanımaktır.

Hafif yapısı ve düşük maliyetli donanım bileşenleri ile Kodo; temel motor kontrolünden başlayıp ROS 2 ve Dijital İkiz entegrasyonlarına kadar uzanan geniş bir geliştirme sürecine sahiptir.

---

## Özet Teknik Özellikler (Quick Specs)

| Bileşen | Açıklama / Teknik Özellik |
|---|---|
| **Kontrolcü** | Arduino Nano (ATmega328P) |
| **Eyleyiciler (3 Eksen)** | 3 x 28BYJ-48 (Bipolar Modifiyeli) |
| **Motor Sürücüsü** | 3 x A4988 Step Motor Driver |
| **Regülatör** | Mini360 Voltaj Düşürücü Regülatör |
| **Güç Kaynağı** | 3S Li-ion Güç Kaynağı (12.6V-2A) |
| **Devre Elemanları** | 2 x Klemens, 3 x 100uF Kondansatör, dişi ve erkek headerlar |
| **Mekanik Gövde** | PLA Pro |

---

## Yazılım & Geliştirme Yol Haritası (Software Roadmap)

Kodo projesi 8 ana aşamadan oluşan bir yazılım geliştirme yol haritasına sahiptir:

- [x] **1. Evre (Tasarım):** Robotun elektronik devresinin ve mekanik unsurlarının tasarımı.
- [x] **2. Evre (Üretim):** Gerekli parçaların ve devrenin üretilip montajlanması.
- [ ] **3. Evre (Temel Kontrol):** Motor kontrollerinin öğrenilmesi ve ilk kontrol yazılımının yazılması.
- [ ] **4. Evre (Haberleşme & Arayüz):** Python tabanlı Seri (UART) haberleşme protokolünün kurulması ve masaüstü arayüz (GUI) yazılımı.
- [ ] **5. Evre (İleri Kontrol & Kinematik):** 3-DOF İleri Kinematik (Forward Kinematics) ve Ters Kinematik (Inverse Kinematics) matematiksel modellerinin entegrasyonu.
- [ ] **6. Evre (Dijital İkiz):** CAD modelinin seri port verileriyle eşzamanlı çalıştığı dijital ikiz (Digital Twin) entegrasyonu.
- [ ] **7. Evre (ROS 2 & Simülasyon):** ROS 2 MoveIt ve Gazebo vb. ortamlara robot modelinin (URDF) aktarılması.
- [ ] **8. Evre (Yapay Zeka & Otonomi):** Görüntü işleme ve yapay zeka algoritmaları ile otonom görev icrası.

---

## Proje Kaynakları

**YAKINDA...** *(GitHub repository bağlantıları eklenecek)*