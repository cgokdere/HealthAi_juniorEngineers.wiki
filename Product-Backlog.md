<h1 style="color: #2c3e50; border-bottom: 2px solid #eee; padding-bottom: 10px;">📋 Product Backlog</h1>

<p>Bu belge, 7 adımlı klinik boru hattı (pipeline) için işlevsel gereksinimleri ve karmaşıklık tahminlerini tanımlar. Tüm Kullanıcı Hikayeleri (User Stories), işlevsel doğruluk, klinik yorumlanabilirlik ve hasta güvenliği uyumluluğunu sağlamak üzere tasarlanmıştır.</p>

<div style="background-color: #f8f9fa; padding: 15px; border-radius: 8px; border: 1px solid #dee2e6; margin-bottom: 20px;">
  <strong>Sprint 1 Notu:</strong> Tüm görevler, teknik karmaşıklık ve klinik risk baz alınarak Story Points (SP) kullanılarak tahmin edilmiştir.
</div>

<h2 style="color: #2980b9;">🚦 MoSCoW Öncelik Efsanesi</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 25px; font-size: 14px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 10px; border: 1px solid #ddd; width: 25%;">Öncelik</th>
    <th style="padding: 10px; border: 1px solid #ddd;">Açıklama</th>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Must Have (M)</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">MVP teslimi için kritik, temel işlevsellik.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Should Have (S)</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">Bir sonraki iterasyonlar için önemli özellikler.</td>
  </tr>
  <tr>
    <td style="padding: 10px; border: 1px solid #ddd;"><b>Could Have (C)</b></td>
    <td style="padding: 10px; border: 1px solid #ddd;">MVP kapsamı dışında, "olsa iyi olur" (Low Priority) özellikleri.</td>
  </tr>
</table>

<h2 style="color: #2c3e50;">🛡️ Wrapper (Global UI)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #f2f2f2;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-001</td><td>Domain pill bar üzerinden tıbbi uzmanlık seçimi</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-002</td><td>Uzmanlık değişimini onayla ve pipeline'ı sıfırla</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-003</td><td>Tüm ekranlarda gizlilik bildirimini göster</td><td align="center">C</td><td align="center">2</td></tr>
</table>

<h2 style="color: #27ae60;">🌐 Step 1: Clinical Context (US-004)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr><td style="width: 80px;">US-004</td><td>Klinik problem, popülasyon ve tahmin edilen sonucu göster</td><td align="center" style="width: 60px;">M</td><td align="center" style="width: 60px;">2</td></tr>
</table>

<h2 style="color: #27ae60;">📊 Step 2: Data Upload & Exploration (US-006 - US-015)</h2>
<p><small><i>Not: US-005 (Yerleşik Veri Seti) bu adım için motor görevi görür.</i></small></p>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-005</td><td>Yerleşik örnek veri setini kullan (Motor US)</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-006</td><td>Özel CSV veri seti yükle</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-007</td><td>CSV dosya formatını ve gereksinimlerini doğrula</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-008</td><td>CSV boyut sınırını uygula (50MB)</td><td align="center">M</td><td align="center">1</td></tr>
  <tr><td>US-009</td><td>Minimum veri seti boyutunu uygula (10 satır)</td><td align="center">M</td><td align="center">1</td></tr>
  <tr><td>US-010</td><td>En az bir sayısal ölçüm sütunu zorunlu kıl</td><td align="center">M</td><td align="center">1</td></tr>
  <tr><td>US-011</td><td>Eksik değer göstergeleriyle sütun özetini görüntüle</td><td align="center">C</td><td align="center">3</td></tr>
  <tr><td>US-012</td><td>Sonuç kategorisi dağılımını görüntüle</td><td align="center">C</td><td align="center">2</td></tr>
  <tr><td>US-013</td><td>Sınıf dengesizliği uyarı banner'ını göster</td><td align="center">C</td><td align="center">2</td></tr>
  <tr><td>US-014</td><td>Hedef ve ölçüm sütunlarını eşleştir (Column Mapper)</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-015</td><td>Column Mapper kaydedilene kadar Adım 3'ü kilitle</td><td align="center">M</td><td align="center">3</td></tr>
</table>

<h2 style="color: #27ae60;">⚙️ Step 3: Data Preparation (US-016 - US-021)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-016</td><td>Eğitim ve test ayrımını (split) ayarla</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-017</td><td>Eksik veri işleme stratejisini seç (Medyan/Mod/Sil)</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-018</td><td>Normalizasyon yöntemini seç (Z-score, Min-Max)</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-019</td><td>Sınıf dengesizliği için SMOTE'u etkinleştir</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-020</td><td>Hazırlık ayarlarını uygula ve karşılaştırmayı göster</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-021</td><td>Adım 3 doğrulanana kadar Adım 4'ü kilitle</td><td align="center">M</td><td align="center">2</td></tr>
</table>

<h2 style="color: #27ae60;">🤖 Step 4: ML Model Training & Hyperparameter Tuning (US-022 - US-026)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-022</td><td>Altı ML modelinden birini seç</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-023</td><td>Varsayılan olarak Otomatik Yeniden Eğitimi etkinleştir</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-024</td><td>Otomatik Eğitim KAPALIYKEN manuel eğitim seçeneği sun</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-025</td><td>Eğitilmiş modelleri karşılaştırma tablosuna ekle</td><td align="center">C</td><td align="center">3</td></tr>
  <tr><td>US-026</td><td>Bir model eğitilene kadar Adım 5'i kilitle</td><td align="center">M</td><td align="center">2</td></tr>
</table>

<h2 style="color: #27ae60;">📈 Step 5: Model Evaluation & Visualization (US-027 - US-030)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #e9f7ef;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-027</td><td>Performans ölçümlerini klinik açıklamalarıyla göster</td><td align="center">M</td><td align="center">5</td></tr>
  <tr><td>US-028</td><td>Klinik etiketli 2x2 konfüzyon matrisini göster</td><td align="center">M</td><td align="center">3</td></tr>
  <tr><td>US-029</td><td>Rehberlik içeren etkileşimli ROC eğrisini göster</td><td align="center">S</td><td align="center">3</td></tr>
  <tr><td>US-030</td><td>Düşük duyarlılık (&lt;%50) için kırmızı uyarı göster</td><td align="center">M</td><td align="center">2</td></tr>
</table>

<h2 style="color: #7f8c8d;">💡 Step 6: Explainability System (MVP Sonrası - US-031 - US-034)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #f8f9fa;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-031</td><td>Sonuçlar hazır olana kadar Adım 6'yı kilitle</td><td align="center">C</td><td align="center">2</td></tr>
  <tr><td>US-032</td><td>Küresel özellik önemini göster (Bar Chart)</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-033</td><td>Tek hasta şelale (waterfall) açıklamasını göster</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-034</td><td>"İlişki vs Nedensellik" hatırlatıcı notunu göster</td><td align="center">C</td><td align="center">1</td></tr>
</table>

<h2 style="color: #7f8c8d;">⚖️ Step 7: Ethics & Bias (MVP Sonrası - US-035 - US-039)</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr style="background-color: #f8f9fa;">
    <th style="padding: 8px; border: 1px solid #ddd; width: 80px;">ID</th>
    <th style="padding: 8px; border: 1px solid #ddd;">Kullanıcı Hikayesi Açıklaması</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Öncelik</th>
    <th style="padding: 8px; border: 1px solid #ddd; width: 60px;">Est. (SP)</th>
  </tr>
  <tr><td>US-035</td><td>Alt grup performans tablosunu göster (Cinsiyet, Yaş)</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-036</td><td>Duyarlılık farkı &gt; %10 ise önyargı uyarısı göster</td><td align="center">C</td><td align="center">3</td></tr>
  <tr><td>US-037</td><td>EU AI Act uyumluluk kontrol listesi (8 madde)</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-038</td><td>Eğitim verisi temsil karşılaştırmasını göster</td><td align="center">C</td><td align="center">5</td></tr>
  <tr><td>US-039</td><td>Gerçek dünya yapay zeka hata vaka incelemelerini göster</td><td align="center">S</td><td align="center">3</td></tr>
</table>

<h2 style="color: #2c3e50;">🎓 Wrapper (Certificate): US-040</h2>
<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 13px;">
  <tr><td style="width: 80px;">US-040</td><td>Tüm adımları tamamladıktan sonra özet sertifikayı indir</td><td align="center" style="width: 60px;">C</td><td align="center" style="width: 60px;">5</td></tr>
</table>