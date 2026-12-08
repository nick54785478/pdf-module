# PDF 企業級核心與單據處理模組 (pdf-module)

![Java](https://img.shields.io/badge/Java-22-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.1-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-DDD%20%7C%20Clean%20%7C%20Hexagonal-blue)
![Engines](https://img.shields.io/badge/Engines-OpenPDF%202.0.4%20%7C%20PDFBox%203.0.8%20%7C%20BIRT%204.20.0-purple)
![Security](https://img.shields.io/badge/Security-BouncyCastle%201.80%20%7C%20AES--256%20%7C%20PAdES-red)
![Tests](https://img.shields.io/badge/Tests-86%20Passed-brightgreen)

> 企業級 PDF 生成、安全防護與逆向解析處理模組。嚴格遵循 **DDD**、**Clean Architecture** 與 **六角形架構 (Ports & Adapters)**，整合三大 PDF 引擎（OpenPDF / Apache PDFBox 3.x / Eclipse BIRT），涵蓋防孤兒像素級排版、視覺化範本渲染、雙軌防偽浮水印、AES-256 權限加解密、PKCS#7 / PAdES 增量數位簽章、結構化文字逆向解析與內嵌圖片 ZIP 抽取。

---

## 目錄導覽

- [核心功能全景](#核心功能全景)
- [文件索引中樞](#文件索引中樞)
  - [依任務情境快速查找](#依任務情境快速查找)
  - [完整專案文件目錄](#完整專案文件目錄)
- [系統架構與設計精要](#系統架構與設計精要)
  - [六角形架構總覽圖](#六角形架構總覽圖)
  - [五大核心設計亮點](#五大核心設計亮點)
- [專案結構與分層職責](#專案結構與分層職責)
- [REST API 端點與 Swagger UI](#rest-api-端點與-swagger-ui)
- [核心技術堆疊](#核心技術堆疊)
- [命名規範與開發準則](#命名規範與開發準則)
- [快速開始與建置指令](#快速開始與建置指令)

---

## 核心功能全景

本模組依據不同業務場景選用最適配的底層引擎，並透過應用層 Port 嚴格隔離技術細節：

| 核心功能 | 能力說明 | 底層引擎 | 核心 Port / Adapter | API 端點 | 深入文件 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **程式化高精確生成** | 像素級排版、通用積木組裝、雙層防孤兒分頁演算法 | `OpenPDF 2.0.4` | `QuotationPdfGeneratorPort` → `OpenQuotationPdfGeneratorAdapter` | `GET /api/v1/quotations/openpdf` | [架構設計](doc/design/openpdf/openpdf_architecture_design.md) · [防孤兒分頁](doc/design/openpdf/openpdf_anti_orphan_pagination_guide.md) |
| **視覺化範本報表生成** | `.rptdesign` XML 版面與程式碼解耦、單例引擎生命週期託管 | `Eclipse BIRT 4.20.0` | `ReportGeneratorPort` → `BirtReportAdapter` | `GET /api/v1/quotations/template` *(別名 `/birt`)* | [BIRT 架構與排障](doc/design/birt/birt_pdf_module_operations_guide.md) |
| **雙軌防偽浮水印** | 支援「生成時單次繪製」與「既有 PDF 通用後製蓋印」，可自訂鋼印樣式 | `OpenPDF 2.0.4` | `PdfWatermarkExecutorPort` → `OpenPdfWatermarkExecutorAdapter` | `POST /api/v1/quotations/watermark` | [雙軌浮水印架構](doc/design/openpdf/openpdf_architecture_design.md) |
| **256-bit AES 加解密** | AES-256 加密、8 項細粒度權限控管、無損解密與密碼錯誤攔截 | `Apache PDFBox 3.0.8` | `PdfSecurityExecutorPort` → `PdfBoxSecurityExecutorAdapter` | `POST /api/v1/quotations/encrypt`<br>`POST /api/v1/quotations/decrypt` | [安全防護設計](doc/design/pdfbox/pdfbox_security_signature_design.md) |
| **PKCS#7 / PAdES 數位簽章** | 增量簽署 (`saveIncremental`)、單據範本感知規範、雙線視覺防偽鋼印 | `PDFBox 3.0.8` + `BouncyCastle 1.80` | `PdfSecurityExecutorPort` + `PdfSignaturePolicy` + `PdfVisualSignatureCustomizer` | `POST /api/v1/quotations/sign` | [簽章體系設計](doc/design/pdfbox/pdfbox_security_signature_design.md) · [憑證與實戰指南](doc/design/pdfbox/pdf_digital_signature_workflow_and_secret_guide.md) |
| **結構化文字逆向解析** | 兩階段管線（全文幾何抽取 → 正則狀態機剖析）還原為強型別 DTO | `Apache PDFBox 3.0.8` | `PdfExtractorPort` → `PdfExtractorAdapter`<br>`QuotationParserPort` → `TextQuotationParserAdapter` | `POST /api/v1/quotations/parse` | [解析器開發指南](doc/design/pdfbox/pdf_parser_development_guide.md) |
| **內嵌圖片抽取與封裝** | 單圖抽取、多頁批次抽取、記憶體 ZIP 串流壓縮與 Base64 輸出 | `Apache PDFBox 3.0.8` | `PdfImageExtractorPort` → `PdfBoxImageExtractorAdapter` | Outbound Port 程式化呼叫 | [圖片抽取設計說明](#4-內嵌圖片二進位抽取與-zip-封裝) |

---

## 文件索引中樞

本專案將架構分析、實作教學、維運排障與測試情境獨立沉澱於 `doc/` 目錄。建議先從下方情境快速定位對應文件，或直接進入總導覽入口：[技術設計文檔導覽](doc/design/README.md) · [測試情境總覽](doc/test/README.md) · [工作區架構規範 (.agents/AGENTS.md)](.agents/AGENTS.md)。

### 依任務情境快速查找

| 我現在想做什麼？ | 建議優先閱讀 |
| :--- | :--- |
| **快速了解三大 PDF 引擎選型與整體六角架構** | [技術設計文檔導覽 (doc/design/README.md)](doc/design/README.md) |
| **新增一張業務單據 PDF 範本**（如出貨單、採購單） | [自定義 OpenPDF 業務範本開發實戰指南 (6 步驟)](doc/design/openpdf/custom_openpdf_template_guide.md) |
| **解決報表跨頁「孤兒簽章頁」排版問題** | [動態資料量智慧防孤兒區塊排版技術指南](doc/design/openpdf/openpdf_anti_orphan_pagination_guide.md) |
| **客製化單據專屬數位簽章規範、外觀印章或管理憑證密鑰** | [PDFBox 安全防護與範本簽章設計](doc/design/pdfbox/pdfbox_security_signature_design.md) → [數位簽章流程與 Secret 指南](doc/design/pdfbox/pdf_digital_signature_workflow_and_secret_guide.md) |
| **用 Swagger / cURL 驗證加解密、簽章與 Adobe 信任清單** | [PDF 數位簽章與安全防護完整測試情境指南](doc/test/pdf_digital_signature_test_scenarios.md) |
| **開發 PDF 逆向解析與文字狀態機剖析器** | [PDF 結構化文字抽取與狀態機剖析開發指南](doc/design/pdfbox/pdf_parser_development_guide.md) |
| **維護 BIRT `.rptdesign`、Docker 中文字型部署與排障** | [Eclipse BIRT 架構與維運排障手冊](doc/design/birt/birt_pdf_module_operations_guide.md) · [維運人員專屬手冊](doc/operations/birt_pdf_module_operations_guide.md) |
| **規劃多租戶 SaaS 化演進**（動態主題、雲端字型池、JSON DSL） | [OpenPDF SaaS 多租戶架構演進與擴充規劃技術手冊](doc/design/openpdf/openpdf_saas_evolution_roadmap.md) |
| **查閱本專案 DDD / Clean Architecture / BDD 開發紅線** | [工作區開發規範與架構準則 (.agents/AGENTS.md)](.agents/AGENTS.md) |

### 完整專案文件目錄

| 分類 | 文件名稱與連結 | 核心內容摘要 | 目標讀者 |
| :--- | :--- | :--- | :--- |
| **總覽入口** | [doc/design/README.md](doc/design/README.md) | 三大技術引擎選型矩陣、六角架構全景圖、FAQ 速查 | 全體成員 |
| **總覽入口** | [doc/test/README.md](doc/test/README.md) | 測試文件清單與自動化測試快速指令 | QA / 開發者 |
| **開發準則** | [.agents/AGENTS.md](.agents/AGENTS.md) | DDD 純淨領域規則、Port/Adapter 隔離、9 大命名規範、BDD 要求 | 開發者 / AI 代理 |
| **OpenPDF** | [openpdf_architecture_design.md](doc/design/openpdf/openpdf_architecture_design.md) | 五大通用排版積木、雙軌浮水印協同架構、範本自治設計 | 架構師 / 開發者 |
| **OpenPDF** | [custom_openpdf_template_guide.md](doc/design/openpdf/custom_openpdf_template_guide.md) | 新增業務單據範本之標準 6 步驟、積木速查手冊、Hook 覆寫 | 報表開發者 |
| **OpenPDF** | [openpdf_anti_orphan_pagination_guide.md](doc/design/openpdf/openpdf_anti_orphan_pagination_guide.md) | 結尾複合區塊原子化 (`setKeepTogether`) + 錨點明細牽引換頁演算法 | 報表開發者 |
| **OpenPDF** | [openpdf_saas_evolution_roadmap.md](doc/design/openpdf/openpdf_saas_evolution_roadmap.md) | 六大 SaaS 多租戶演進維度、雲端字型快取、DSL、5 階段藍圖 | 架構師 / Tech Lead |
| **Eclipse BIRT** | [birt_pdf_module_operations_guide.md](doc/design/birt/birt_pdf_module_operations_guide.md) | Spring 單例 BIRT 引擎管理、`.rptdesign` 維護、六大故障排障 SOP | 維運 / 報表設計師 |
| **PDFBox** | [pdf_parser_development_guide.md](doc/design/pdfbox/pdf_parser_development_guide.md) | 兩階段管線剖析（幾何文字抽取 → 正則狀態機）、千分位去噪容錯 | 後端開發者 |
| **PDFBox** | [pdfbox_security_signature_design.md](doc/design/pdfbox/pdfbox_security_signature_design.md) | 256-bit AES、`PdfDocumentTemplate` 簽章 Hook、Policy 與 Customizer 體系 | 資安 / 架構師 |
| **PDFBox** | [pdf_digital_signature_workflow_and_secret_guide.md](doc/design/pdfbox/pdf_digital_signature_workflow_and_secret_guide.md) | ByteRange 挖洞原理、PKCS#7/PAdES、keytool 產製與 AATL/HSM 管理 | 資安 / 開發者 |
| **測試指南** | [pdf_digital_signature_test_scenarios.md](doc/test/pdf_digital_signature_test_scenarios.md) | TC-01 ~ TC-09 測試矩陣、Swagger/cURL 實操、Adobe 本機驗證 SOP | QA / 開發者 |
| **維運手冊** | [doc/operations/birt_pdf_module_operations_guide.md](doc/operations/birt_pdf_module_operations_guide.md) | 生產環境部署、容器化中文字型安裝與系統維運檢核 | DevOps / SRE |

---

## 系統架構與設計精要

### 六角形架構總覽圖

```mermaid
flowchart LR
    subgraph Presentation ["Presentation Layer (表現層)"]
        Ctrl["QuotationController (REST API)"]
        ExHandler["GlobalExceptionHandler (JSON 錯誤轉換)"]
        ResAsm["QuotationResourceAssembler (防腐層 ACL)"]
    end

    subgraph Application ["Application Layer (應用層)"]
        InPorts["Inbound Ports (7 UseCases)"]
        AppSvc["QuotationApplicationService"]
        OutPorts["Outbound Ports (8 Ports)"]
    end

    subgraph Infrastructure ["Infrastructure Layer (基礎設施層)"]
        OpenPdfSys["OpenPDF 子系統 (通用積木 / 業務範本 / 浮水印)"]
        BirtSys["Eclipse BIRT 子系統 (ReportEngine / .rptdesign)"]
        PdfBoxSys["PDFBox 3.x 子系統 (安全簽章 / 文字剖析 / 圖片抽取)"]
    end

    subgraph Config ["Configuration Layer (配置層)"]
        FontProps["PdfFontProperties (pdf.font.*)"]
        OpenApi["OpenApiConfig (Swagger 3.0)"]
    end

    Ctrl --> ResAsm --> InPorts --> AppSvc --> OutPorts
    OutPorts --> OpenPdfSys
    OutPorts --> BirtSys
    OutPorts --> PdfBoxSys
    FontProps -.-> OpenPdfSys
    FontProps -.-> PdfBoxSys
```

### 五大核心設計亮點

#### 1. OpenPDF 通用排版積木與雙層防孤兒分頁
- **積木下沉、範本自治**：`infrastructure/openpdf/core/` 嚴格保持業務中立，提供 `OpenPdfFontProvider`（單例字型快取）、`OpenPdfStylePalette`（調色盤 Token）、`OpenPdfCellFactory`（通用儲存格工廠）、`OpenPdfWatermarkStyle`（通用浮水印樣式與 Builder）與 `OpenPdfPageEventHelper`（頁首尾生命週期鈎子與雙階段總頁數填寫）。具體業務樣式與專屬頁碼完全內聚於 `template/impl/BomQuotationPdfTemplate`。
- **雙層防孤兒機制**：結合「結尾複合區塊原子化 (`setKeepTogether(true)`)」與「錨點明細牽引換頁演算法」，確保任意資料量下最後一頁絕不出現孤立的條款或簽章框。
- 詳見：[OpenPDF 整體架構設計](doc/design/openpdf/openpdf_architecture_design.md) · [防孤兒分頁技術指南](doc/design/openpdf/openpdf_anti_orphan_pagination_guide.md)。

#### 2. 浮水印雙軌協同架構 (Dual-Track Watermark)
- **軌道一（生成時單次印製）**：OpenPDF 產製報表時，直接於 `onEndPage` 事件一次繪製浮水印，零二次讀寫 I/O 開銷，並支援各範本覆寫 `getWatermarkStyle()` 客製專屬防偽雙線鋼印。
- **軌道二（後製通用蓋印）**：針對 BIRT 產出之報表或使用者上傳的任意既有 PDF，經由 `PdfWatermarkExecutorPort` (`OpenPdfWatermarkExecutorAdapter`) 透過 `PdfStamper` 疊加 45° 半透明微軟正黑體浮水印。

#### 3. Apache PDFBox 3.x 安全防護與範本感知數位簽章體系
- **軍規級加解密**：全面由 `@Primary` `PdfBoxSecurityExecutorAdapter` 驅動 256-bit AES 加密與 8 項 `AccessPermission` 權限控管；解密時驗證憑據並透過 `setAllSecurityToBeRemoved(true)` 無損清除限制，密碼錯誤則經 `GlobalExceptionHandler` 統一攔截回傳 400 JSON (`ErrorOccurredResource`)。
- **範本感知簽章規範與平滑降級**：各單據範本（`PdfDocumentTemplate`）可覆寫 `getSignaturePolicy()`、`getVisualSignatureCustomizer()` 與預設理由/地點（如 `bom` 範本自動套用歐盟 `PAdESCompliantSignaturePolicy` 與硃砂紅雙線放行鋼印）；未指定範本或未覆寫時，自動平滑降級至系統預設 `DefaultPdfSignaturePolicy` 與 `DefaultPdfBoxVisualSignatureCustomizer`。
- **增量簽署完整性**：嚴格採用 `doc.saveIncremental(...)` 與 RFC 5652 / PKCS#7 ByteRange 雜湊機制，保留原檔完整性與不可否認性。
- 詳見：[PDFBox 安全與簽章設計文檔](doc/design/pdfbox/pdfbox_security_signature_design.md) · [數位簽章流程與憑證密鑰指南](doc/design/pdfbox/pdf_digital_signature_workflow_and_secret_guide.md)。

#### 4. 內嵌圖片二進位抽取與 ZIP 封裝
- 透過純 Java 端口 `PdfImageExtractorPort` 與 `PdfBoxImageExtractorAdapter`，不污染 Spring / Web 技術物件，以原生 `byte[]`、`InputStream` 與 DTO (`PdfImageGottenResult`) 提供：
  - **單圖即時抽取**：`extractFirstImage(...)` / `extractFirstImageAsBase64(...)`。
  - **多頁批次抽取**：`extractAllImages(...)` 掃描全部頁面 `PDResources` XObject。
  - **記憶體 ZIP 串流封裝**：`extractAllImagesAsZip(...)` / `extractAllImagesAsZipBase64(...)`，自動以標準檔名（如 `image_001_p1_name.png`）壓縮封裝，便於歸檔或前端下載。

#### 5. 字型路徑外部化與多層容錯載入
- 所有字型路徑集中由配置層 `config/PdfFontProperties` 透過 `application.properties` 管理，並由基礎設施層（OpenPDF 與 PDFBox 簽章視覺客製器）依賴注入，實現 **Classpath → 開發本機路徑 → 作業系統系統字型** 三階容錯備援：
  ```properties
  pdf.font.path=fonts/MSJHL.TTC
  pdf.font.dev-fallback-path=src/main/resources/fonts/MSJHL.TTC
  pdf.font.system-fallback-path=C:/Windows/Fonts/msjh.ttc
  ```

---

## 專案結構與分層職責

本模組嚴格遵守 [.agents/AGENTS.md](.agents/AGENTS.md) 定義的五層分層邊界：

| 分層套件 | 架構定位 | 核心職責與紅線規範 |
| :--- | :--- | :--- |
| **`domain/`** | 領域層 (Domain Layer) | 純 Java 實作，**嚴禁**依賴 Spring、JPA、Hibernate、Jackson 或 Lombok；領域規則與不變條件內聚於 Aggregate。 |
| **`application/`** | 應用層 (Application Layer) | 流程編排與 UseCase 調度。`port/in/` (`*UseCase`) 與 `port/out/` (`*Port`) **嚴禁**接發技術類物件；`shared/dto/` 與 `shared/view/` 為純資料載體，轉換交由 `assembler/`。 |
| **`infrastructure/`** | 基礎設施層 (Outbound Adapters) | 收納 OpenPDF / BIRT / PDFBox 子系統、`persistence/` 與 `messaging/`；統一由 `adapter/` (`*Adapter`) 實作應用層 Outbound Port。 |
| **`presentation/`** | 表現層 (Inbound Adapters) | REST Controller 與全域例外處理 (`GlobalExceptionHandler`)；`resource/in/` 與 `resource/out/` 為純資料載體，由 `assembler/` 負責防腐層轉換。 |
| **`config/`** | 配置層 (The Dirtiest Layer) | 集中管理 Spring `@Configuration`、`@ConfigurationProperties` (`PdfFontProperties`) 與 OpenAPI (`OpenApiConfig`)，嚴禁散落於業務分層。 |

<details>
<summary>📂 點擊展開完整專案目錄結構樹 (src / doc / resources / test)</summary>

```text
src/main/java/com/example/demo/
├── PdfModuleApplication.java
│
├── domain/                                          # 領域層 (純 Java，零框架依賴)
│   └── package-info.java
│
├── application/                                     # 應用層 (UseCase 編排與 Port 契約)
│   ├── port/
│   │   ├── in/                                      # Inbound Ports (*UseCase)
│   │   │   ├── GenerateQuotationPdfUseCase.java     # 報價單 PDF 產出 (OpenPDF 程式化)
│   │   │   ├── GenerateTemplateQuotationPdfUseCase.java # 報價單 PDF 產出 (BIRT 範本驅動)
│   │   │   ├── ParseQuotationPdfUseCase.java        # 報價單 PDF 逆向解析 (PDFBox)
│   │   │   ├── AddWatermarkUseCase.java             # 通用 PDF 浮水印蓋印
│   │   │   ├── EncryptPdfUseCase.java               # PDF 256-bit AES 加密與權限控管
│   │   │   ├── DecryptPdfUseCase.java               # 受保護 PDF 密碼解密
│   │   │   └── SignPdfUseCase.java                  # PDF PKCS#7 / PAdES 數位簽章
│   │   └── out/                                     # Outbound Ports (*Port)
│   │       ├── QuotationPdfGeneratorPort.java       # 報價單 PDF 產出端口 (支援單次浮水印)
│   │       ├── ReportGeneratorPort.java             # 範本報表引擎產出端口
│   │       ├── PdfExtractorPort.java                # PDF 文字與幾何抽取端口
│   │       ├── QuotationParserPort.java             # 報價單文字語法剖析端口
│   │       ├── PdfWatermarkExecutorPort.java        # 通用 PDF 後製浮水印蓋印端口
│   │       ├── PdfSecurityExecutorPort.java         # PDF 加解密與數位簽章端口
│   │       ├── PdfImageExtractorPort.java           # PDF 內嵌圖片抽取與 ZIP 封裝端口
│   │       └── MockServicePort.java                 # 模擬報價單資料提供端口
│   ├── service/
│   │   └── QuotationApplicationService.java         # 應用服務 (實作所有 Inbound UseCases)
│   ├── assembler/
│   │   └── QuotationReportAssembler.java            # BIRT 報表參數與腳本資料集組裝器
│   └── shared/                                      # 共用命令、查詢、DTO、投影與安全枚舉
│       ├── command/
│       │   ├── ParseQuotationPdfCommand.java
│       │   ├── AddWatermarkCommand.java
│       │   ├── EncryptPdfCommand.java
│       │   ├── DecryptPdfCommand.java
│       │   └── SignPdfCommand.java
│       ├── query/
│       │   └── GetQuotationQuery.java
│       ├── dto/
│       │   ├── QuotationGottenResult.java
│       │   ├── QuotationItemGottenResult.java
│       │   ├── PdfTextPositionGottenResult.java
│       │   ├── PdfColumnRect.java
│       │   └── PdfImageGottenResult.java
│       ├── security/
│       │   ├── PdfCertificationLevel.java           # DocMDP 認證等級 (0~3)
│       │   └── PdfSignatureSubFilter.java           # PKCS#7 / PAdES 子過濾器枚舉
│       └── view/
│           └── package-info.java
│
├── infrastructure/                                  # 基礎設施層 (Outbound Adapters 與引擎子系統)
│   ├── openpdf/                                     # 【OpenPDF 子系統】
│   │   ├── core/                                    # 業務中立之通用排版積木
│   │   │   ├── OpenPdfFontProvider.java             # 字型單例快取與三階容錯載入
│   │   │   ├── OpenPdfStylePalette.java             # 色彩與幾何常數 Token
│   │   │   ├── OpenPdfCellFactory.java              # 儲存格、鍵值對與分隔線工廠
│   │   │   ├── OpenPdfWatermarkStyle.java           # 通用浮水印樣式與 Builder
│   │   │   └── OpenPdfPageEventHelper.java          # 頁首尾鈎子、雙階段頁碼與空間度量基底
│   │   └── template/
│   │       ├── PdfDocumentTemplate.java             # 業務範本抽象契約 (浮水印 / 簽章 Hook)
│   │       └── impl/
│   │           └── BomQuotationPdfTemplate.java     # BOM 報價單實作 (雙層防孤兒、專屬頁碼與鋼印)
│   ├── pdfbox/                                      # 【Apache PDFBox 3.x 安全簽章子系統】
│   │   └── security/
│   │       ├── BouncyCastlePdfBoxSignatureInterface.java # 增量 PKCS#7 / CMS 簽名核心
│   │       ├── policy/
│   │       │   ├── PdfSignaturePolicy.java          # 簽章規範抽象契約
│   │       │   └── impl/
│   │       │       ├── DefaultPdfSignaturePolicy.java        # @Primary 企業標準簽章規範
│   │       │       ├── PAdESCompliantSignaturePolicy.java    # 歐盟 PAdES / CAdES 規範 (DocMDP=2)
│   │       │       └── StrictArchivalSignaturePolicy.java    # 法務封存規範 (DocMDP=1)
│   │       └── customizer/
│   │           ├── PdfVisualSignatureCustomizer.java         # 視覺印章繪製契約
│   │           └── impl/
│   │               ├── DefaultPdfBoxVisualSignatureCustomizer.java # @Primary 雙線防偽鋼印
│   │               └── BomQuotationVisualSignatureCustomizer.java  # BOM 硃砂紅放行鋼印
│   ├── adapter/                                     # 基礎設施匯聚出口 (實作 Outbound Port)
│   │   ├── OpenQuotationPdfGeneratorAdapter.java    # OpenPDF 報價單生成適配器
│   │   ├── BirtReportAdapter.java                   # Eclipse BIRT 報表渲染適配器
│   │   ├── OpenPdfWatermarkExecutorAdapter.java     # OpenPDF 後製浮水印適配器
│   │   ├── PdfBoxSecurityExecutorAdapter.java       # @Primary PDFBox 安全加解密與數位簽章適配器
│   │   ├── OpenPdfSecurityExecutorAdapter.java      # OpenPDF 128-bit 安全備援適配器
│   │   ├── PdfExtractorAdapter.java                 # PDFBox 文字抽取適配器
│   │   ├── TextQuotationParserAdapter.java          # 正則狀態機報價單剖析適配器
│   │   ├── PdfBoxImageExtractorAdapter.java         # PDFBox 圖片抽取與 ZIP 封裝適配器
│   │   └── MockServiceAdapter.java                  # 模擬資料提供適配器
│   ├── persistence/                                 # ORM 持久化層 (entity / repository)
│   └── messaging/                                   # 訊息佇列介接層
│
├── presentation/                                    # 表現層 (REST API 與防腐轉換)
│   ├── controller/
│   │   └── QuotationController.java                 # 報價單生成、浮水印、加解密、簽章與解析端點
│   ├── exception/
│   │   └── GlobalExceptionHandler.java              # 全域例外攔截 (含密碼錯誤 400 JSON 轉換)
│   ├── assembler/
│   │   └── QuotationResourceAssembler.java          # Resource <-> Command / Query / DTO 防腐組裝器
│   └── resource/
│       ├── in/                                      # Request Resources (V + N + Resource)
│       │   ├── GetQuotationPdfResource.java
│       │   ├── GenerateQuotationPdfResource.java
│       │   └── QuotationItemResource.java
│       └── out/                                     # Response Resources (N + Ved + Resource)
│           ├── QuotationParsedResource.java
│           ├── QuotationItemParsedResource.java
│           └── ErrorOccurredResource.java
│
└── config/                                          # 配置層 (全域技術設定集中管理)
    ├── OpenApiConfig.java                           # OpenAPI 3.0 / Swagger UI 元資料配置
    └── PdfFontProperties.java                       # pdf.font.* 字型外部化配置屬性

src/main/resources/
├── application.properties                           # 應用程式編碼、OpenAPI 與 pdf.font.* 配置
├── fontsConfig.xml                                  # BIRT 報表字型路徑配置
├── fonts/
│   ├── MSJHL.TTC                                    # 微軟正黑體 Light (中文字型主體)
│   └── kaiu_eudc.ttf                                # 標楷體 EUDC 造字檔
├── templates/
│   └── bom_quotation_template.rptdesign             # Eclipse BIRT 報價單範本
└── example/
    └── bom_quotation_template.pdf                   # BOM 報價單 PDF 輸出範例

src/test/java/com/example/demo/
├── PdfModuleApplicationTests.java                   # Spring Boot 上下文載入驗證
├── application/service/QuotationApplicationServiceTest.java
├── config/
│   ├── OpenApiConfigTest.java
│   └── PdfFontPropertiesTest.java
├── infrastructure/
│   ├── openpdf/core/OpenPdfFontProviderTest.java
│   └── adapter/
│       ├── OpenPdfQuotationAdapterTest.java
│       ├── BirtReportAdapterTest.java
│       ├── OpenPdfWatermarkAdapterTest.java
│       ├── OpenPdfSecurityExecutorAdapterTest.java
│       ├── PdfBoxSecurityExecutorAdapterTest.java
│       ├── PdfBoxAdapterTest.java
│       ├── PdfBoxImageExtractorAdapterTest.java
│       ├── TextQuotationParserAdapterTest.java
│       └── MockServiceAdapterTest.java
├── presentation/controller/
│   ├── QuotationControllerTest.java
│   └── GlobalExceptionHandlerTest.java
└── util/SampleBomPdfGenerator.java                  # 測試樣本 PDF 產生工具
```

</details>

---

## REST API 端點與 Swagger UI

所有端點統一掛載於 `/api/v1/quotations`：

| HTTP | URL 路徑 | 主要參數 | 功能說明 | 底層引擎 | 回傳格式 (成功 / 錯誤) | 關鍵標頭 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/api/v1/quotations/openpdf` | `id`, `watermark`, `download` (預設 `true`) | 程式化生成防孤兒排版 BOM 報價單，支援生成時單次印製專屬鋼印浮水印 | `OpenPDF 2.0.4` | `application/pdf` / `application/json` | `X-Pdf-Engine: OpenPDF` |
| **GET** | `/api/v1/quotations/template`<br>*(別名 `/birt`)* | `id`, `watermark`, `download` (預設 `true`) | 以 `.rptdesign` 渲染報價單，支援後製通用浮水印 | `Eclipse BIRT 4.20.0` | `application/pdf` / `application/json` | `X-Pdf-Engine: BIRT (Template)` |
| **POST** | `/api/v1/quotations/watermark` | `file` (必填), `watermark` (必填), `download` | 上傳任意 PDF，每頁置中加蓋 45° 半透明微軟正黑體浮水印 | `OpenPDF 2.0.4` | `application/pdf` / `application/json` | `X-Pdf-Engine: OpenPDF (Watermark)` |
| **POST** | `/api/v1/quotations/encrypt` | `file` (必填), `userPassword`, `ownerPassword`, `allowPrinting`, `allowCopy`, `download` | 256-bit AES 軍規級加密與檢視/列印/複製權限控管 | `Apache PDFBox 3.0.8` | `application/pdf` / `application/json` | `X-Pdf-Engine: PDFBox (Security)` |
| **POST** | `/api/v1/quotations/decrypt` | `file` (必填), `password`, `download` | 驗證密碼並無損解除加密與操作限制（密碼錯誤回傳 400 JSON） | `Apache PDFBox 3.0.8` | `application/pdf` / `application/json` | `X-Pdf-Engine: PDFBox (Security)` |
| **POST** | `/api/v1/quotations/sign` | `file` (必填), `keystore` (`.p12`/`.pfx`), `password` (必填), `template` (如 `bom`), `alias`, `reason`, `location`, `contact`, `visual`, `page`, `download` | PKCS#7 / PAdES 增量數位簽章與雙線防偽視覺鋼印（支援範本感知與平滑降級） | `PDFBox 3.0.8` + `BouncyCastle 1.80` | `application/pdf` / `application/json` | `X-Pdf-Engine: PDFBox (Digital Signature)` |
| **POST** | `/api/v1/quotations/parse` | `file` (必填) | 逆向抽取 PDF 文字並以正則狀態機解析為結構化報價單 JSON | `Apache PDFBox 3.0.8` | `application/json` | `QuotationParsedResource` |

> **設計要點**：
> - **下載與預覽切換**：`download=true` 回傳 `Content-Disposition: attachment`（Swagger UI 自動顯示 Download 按鈕）；`download=false` 回傳 `inline` 供瀏覽器直接預覽。
> - **統一錯誤回應**：所有檢核失敗、空檔案與密碼錯誤（`InvalidPasswordException` / `BadPasswordException`）均由 `GlobalExceptionHandler` 攔截，強制以 `application/json` 回傳標準 `ErrorOccurredResource`。
> - **互動式 API 文件**：啟動服務後即可開啟 Swagger UI（`http://localhost:8080/swagger-ui.html`）或檢視 OpenAPI 3.0 JSON（`http://localhost:8080/v3/api-docs`）。

---

## 核心技術堆疊

| 類別 | 技術與版本 | 用途說明 |
| :--- | :--- | :--- |
| **語言與框架** | Java 22 · Spring Boot 4.1.1 | WebMVC、Bean Validation、依賴注入與外部化配置 |
| **程式化 PDF 引擎** | [OpenPDF 2.0.4](https://github.com/LibrePDF/OpenPDF) | 像素級商務單據排版、雙軌浮水印蓋印、128-bit 備援安全適配 |
| **範本報表引擎** | [Eclipse BIRT Runtime 4.20.0](https://eclipse.dev/birt/) | `.rptdesign` 視覺化報表範本渲染 |
| **解析與安全引擎** | [Apache PDFBox 3.0.8](https://pdfbox.apache.org/) | 文字逆向抽取、內嵌圖片抽取、256-bit AES 加解密、增量數位簽章 |
| **密碼學引擎** | [BouncyCastle 1.80](https://www.bouncycastle.org/) | PKCS#12 金鑰庫解析、X.509 憑證鏈與 CMS/PKCS#7 簽章演算法 |
| **API 文件與驗證** | SpringDoc OpenAPI 2.8.5 · Jakarta Validation | Swagger UI 3.0 互動式規格與宣告式參數檢核 |
| **持久化與測試** | Spring Data JPA · H2 · JUnit 5 · Mockito | 記憶體資料庫支援與全分層 BDD 單元/整合測試 |

---

## 命名規範與開發準則

系統內所有物件必須嚴格遵守 [.agents/AGENTS.md](.agents/AGENTS.md) 規範之 9 大類別命名規則：

| 類別 | 命名規則 | 本模組實際範例 |
| :--- | :--- | :--- |
| **1. Request** | `V + N + Resource` | `GetQuotationPdfResource`, `GenerateQuotationPdfResource` |
| **2. Response** | `N + Ved + Resource` | `QuotationParsedResource`, `QuotationItemParsedResource`, `ErrorOccurredResource` |
| **3. Event** | `N + Ved + Event` | `PdfGeneratedEvent`, `PdfProcessedEvent` |
| **4. Command** | `V + N + Command` | `ParseQuotationPdfCommand`, `AddWatermarkCommand`, `EncryptPdfCommand`, `DecryptPdfCommand`, `SignPdfCommand` |
| **5. Query** | `V + N + Query` | `GetQuotationQuery` |
| **6. DTO** | `N + Gotten/Searched + Result` | `QuotationGottenResult`, `QuotationItemGottenResult`, `PdfTextPositionGottenResult`, `PdfImageGottenResult` |
| **7. Projection** | `N + Gotten/Searched + View` | `PdfGottenView`, `PdfSearchedView` |
| **8. Port** | In: `...UseCase` / Out: `...Port` | In: `GenerateQuotationPdfUseCase`, `SignPdfUseCase` 等<br>Out: `QuotationPdfGeneratorPort`, `PdfSecurityExecutorPort`, `PdfImageExtractorPort` 等 |
| **9. Adapter** | In: `...ApplicationService` / Out: `...Adapter` | In: `QuotationApplicationService`<br>Out: `OpenQuotationPdfGeneratorAdapter`, `PdfBoxSecurityExecutorAdapter`, `PdfBoxImageExtractorAdapter` 等 |

**開發與測試強制要求**：
1. **完整 Javadoc**：所有介面、類別、DTO、Port、Adapter 與關鍵業務方法須載明架構角色、參數與例外語意。
2. **UseCase 必測**：每個 UseCase 與適配器須涵蓋正常流程、邊界條件與異常分支測試。
3. **BDD Gherkin 註解**：所有測試方法上方須以 `Feature / Scenario / Given / When / Then` 描述驗證情境。
4. **乾淨 Import**：禁止行內撰寫全路徑類別名稱 (Fully Qualified Class Names)。

---

## 快速開始與建置指令

使用專案內建的 Maven Wrapper 即可編譯、驗證所有測試與啟動服務：

```powershell
# 1. 執行全模組編譯與單元/整合測試
.\mvnw.cmd test

# 2. 打包專案
.\mvnw.cmd clean package

# 3. 本地啟動 Spring Boot 服務 (啟動後存取 http://localhost:8080/swagger-ui.html)
.\mvnw.cmd spring-boot:run
```

> 更多端到端測試案例（含憑證產製、cURL 範例與 Adobe Reader 簽章驗證）請參閱 [PDF 數位簽章與安全防護測試情境指南](doc/test/pdf_digital_signature_test_scenarios.md)。
