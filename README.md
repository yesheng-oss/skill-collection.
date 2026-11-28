# SkillHub 多领域 Skills 仓库

此仓库整理 49 个可独立识别的 Agent Skills，覆盖财务、电商经营和运营交付。每个技能位于 `skills/<slug>/SKILL.md`，可单独安装。Skill 源文件保留上游许可，并在各目录的 `SOURCE.md` 标注来源。此仓库不对上游内容重新授权。

## 安装

使用支持 Agent Skills 的安装器时，可先列出仓库技能，再安装单项：

```bash
npx skills add yesheng-oss/skill-collection. --list
npx skills add yesheng-oss/skill-collection. --skill coupler-ecom-analytics
```

SkillHub 可通过仓库链接导入后选择单项 Skill。部分上游技能预期 Coupler、QuickBooks、Xero、Wilson 或其他连接器；没有相应连接器时，需要改用用户提供的文件并调整执行方式。

## 技能目录

### 财务与会计

| Skill ID | 显示名称 | 上游来源 |
|---|---|---|
| `coupler-finance-analytics` | Finance Analytics | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-quickbooks-budget-vs-actual-variance` | QuickBooks Budget vs Actual | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-quickbooks-profit-and-loss-review` | QuickBooks P&L Review | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-xero-budget-vs-actual-variance` | Xero Budget vs Actual | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-xero-profit-and-loss-review` | Xero P&L Review | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `openaccountant-break-even-calc` | Break Even Calculator | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-cash-flow-forecast` | Cash Flow Forecast | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-client-profitability` | Client Profitability | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-month-end-close` | Month End Close | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-profit-loss` | Profit and Loss | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-runway-calculator` | Runway Calculator | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-seasonal-patterns` | Seasonal Patterns | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `openaccountant-revenue-concentration` | Revenue Concentration | [openaccountant/skills](https://github.com/openaccountant/skills) |
| `aiskillpod-budget-variance-note` | Budget Variance Note | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-expense-policy-check` | Expense Policy Check | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-monthly-kpi-summary` | Monthly KPI Summary | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-month-end-close-checklist` | Month End Close Checklist | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |

### 电商经营

| Skill ID | 显示名称 | 上游来源 |
|---|---|---|
| `coupler-ecom-analytics` | Ecommerce Analytics | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-cin7-reorder-point-and-stock-cover` | Cin7 Reorder Point and Stock Cover | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-customer-retention-and-ltv` | Shopify Customer Retention and LTV | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-discount-code-performance` | Shopify Discount Code Performance | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-inventory-report-and-stockout-forecast` | Shopify Inventory and Stockout Forecast | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-product-and-variant-performance` | Shopify Product and Variant Performance | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-refunds-and-returns-report` | Shopify Refunds and Returns | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-sales-by-country-and-market` | Shopify Sales by Country and Market | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-shopify-sales-report` | Shopify Sales Report | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-klaviyo-revenue-share-of-shopify-sales` | Klaviyo Revenue Share of Shopify Sales | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-klaviyo-email-deliverability-check` | Klaviyo Email Deliverability | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-klaviyo-flow-performance-vs-benchmarks` | Klaviyo Flow Performance | [coupler-io/skills](https://github.com/coupler-io/skills) |
| `coupler-gorgias-support-tickets-per-order` | Gorgias Support Tickets per Order | [coupler-io/skills](https://github.com/coupler-io/skills) |

### 运营与交付

| Skill ID | 显示名称 | 上游来源 |
|---|---|---|
| `tidyflow-client-status-update` | Client Status Update | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-document-chasing` | Document Chasing | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-new-client-onboarding` | New Client Onboarding | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-engagement-letter` | Engagement Letter | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-price-increase-letter` | Price Increase Letter | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-proposal-writing` | Proposal Writing | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-extension-communications` | Tax Extension Communications | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-organizer-follow-up` | Tax Organizer Follow Up | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-client-cleanup-triage` | Client Cleanup Triage | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-month-end-close-checklist` | Month End Close Checklist | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-scope-creep-response` | Scope Creep Response | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `tidyflow-tidyflow-document-chaser` | Tidyflow Document Chaser | [tidyflowhq/accounting-firm-skills](https://github.com/tidyflowhq/accounting-firm-skills) |
| `aiskillpod-customer-onboarding-plan` | Customer Onboarding Plan | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-employee-onboarding-plan` | Employee Onboarding Plan | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-meeting-agenda` | Meeting Agenda | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-meeting-minutes` | Meeting Minutes | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-project-kickoff-brief` | Project Kickoff Brief | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-sop-writer` | SOP Writer | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |
| `aiskillpod-weekly-client-report` | Weekly Client Report | [tomoyaf/aiskillpod-skills](https://github.com/tomoyaf/aiskillpod-skills) |

## 许可与来源

此仓库聚合第三方 Agent Skills。每个技能目录都附有上游许可证和来源说明。请在使用、修改、再发布或商业分发前阅读相应目录中的 `LICENSE`；各项目的许可条件独立适用。没有许可证的仓库内容不纳入此合集。
