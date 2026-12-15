---
generated_at: '2026-12-15'
category_descriptions:
  limits-quotas: 'Limits, thresholds, and taxonomies for Image Analysis: category
    lists, adult content scores, object/people detection constraints, smart-crop behavior,
    and OCR language support.'
  deployment: Installing, configuring, and running the Azure AI Vision Read OCR container
    locally or on-premises, including prerequisites, deployment steps, and runtime
    settings.
  configuration: Configuring Vision Read OCR containers and setting up Azure Blob
    Storage access for image input, including environment settings, storage permissions,
    and connection details.
  integrations: How to call and configure Azure Vision/Read APIs and SDKs for OCR,
    embeddings, thumbnails, background removal, domain models, and live video frame
    analysis.
  decision-making: Guidance on migrating and upgrading Azure Vision Image Analysis
    and Read OCR apps/containers, including choosing migration paths and moving from
    v2.x to v3.x APIs.
skill_description: Expert knowledge for Azure AI Vision development including decision
  making, limits & quotas, configuration, integrations & coding patterns, and deployment.
  Use when using Image Analysis, Read OCR containers, smart-crop thumbnails, background
  removal, or video frame analysis, and other Azure AI Vision related development
  tasks. Not for Azure AI Custom Vision (use azure-custom-vision), Azure AI Video
  Indexer (use azure-video-indexer), Azure AI Document Intelligence (use azure-document-intelligence),
  Azure AI Immersive Reader (use azure-immersive-reader).
use_when: Use when using Image Analysis, Read OCR containers, smart-crop thumbnails,
  background removal, or video frame analysis, and other Azure AI Vision related development
  tasks.
confusable_not_for: Not for Azure AI Custom Vision (use azure-custom-vision), Azure
  AI Video Indexer (use azure-video-indexer), Azure AI Document Intelligence (use
  azure-document-intelligence), Azure AI Immersive Reader (use azure-immersive-reader).
---
# Azure AI Vision Crawl Report

## Summary

- **Total Pages**: 45
- **Fetched**: 45
- **Fetch Failed**: 0
- **Classified**: 20
- **Unclassified**: 25

### Incremental Update
- **New Pages**: 0
- **Updated Pages**: 6
- **Unchanged**: 39
- **Deleted Pages**: 0
- **Compared With**: `/home/runner/work/1/s/Agent-Skills/products/azure-ai-vision/azure-ai-vision.csv`

## Classification Statistics

| Type | Count | Percentage |
|------|-------|------------|
| configuration | 2 | 4.4% |
| decision-making | 3 | 6.7% |
| deployment | 1 | 2.2% |
| integrations | 7 | 15.6% |
| limits-quotas | 7 | 15.6% |
| *(Unclassified)* | 25 | 55.6% |

## Changes

### Updated Pages

- [What is Azure Vision?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview)
  - Updated: 2026-02-25T02:49:00.000Z → 2026-11-17T19:54:00.000Z
- [Generate alt text for images](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/use-case-alt-text)
  - Updated: 2026-04-01T06:05:00.000Z → 2026-10-19T22:12:00.000Z
- [Overview](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/sdk/overview-sdk)
  - Updated: 2026-01-29T23:08:00.000Z → 2026-10-19T22:12:00.000Z
- [Generate a smart-cropped thumbnail](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/generate-thumbnail)
  - Updated: 2026-04-01T06:05:00.000Z → 2026-10-19T22:12:00.000Z
- [Smart-cropped thumbnails](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-generate-thumbnails-40)
  - Updated: 2026-04-01T06:05:00.000Z → 2026-10-19T22:12:00.000Z
- [Multimodal embeddings](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-image-retrieval)
  - Updated: 2025-09-16T08:00:00.000Z → 2026-11-17T19:54:00.000Z

## Classified Pages

| TOC Title | Type | Confidence | Reason |
|-----------|------|------------|--------|
| [Category taxonomy](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/category-taxonomy) | limits-quotas | 0.85 | Provides the full list of 86 category identifiers; this is a definitive capability reference (enumerated set) that functions as a limit/coverage catalog. |
| [Configure containers](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/computer-vision-resource-container-config) | configuration | 0.85 | Explicitly about configuring required and optional container settings via docker run arguments; such pages normally list environment variables, billing settings, and their allowed values/defaults, which are product-specific configuration parameters. |
| [Language support](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/language-support) | limits-quotas | 0.75 | Language support pages typically enumerate exact supported languages and sometimes feature-specific coverage; this is concrete capability data not inferable from training and functions as a limits/coverage reference. |
| [Migrate from Image Analysis](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options) | decision-making | 0.72 | The page provides product-specific migration guidance from the retiring Azure Vision in Foundry Tools Image Analysis API to alternative services, including scenario-based recommendations and selection guidance to ensure business continuity. This is expert decision-making content about when and how to choose replacement services rather than generic conceptual information. |
| [Call the Analyze API](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-analyze-image) | integrations | 0.70 | How-to for calling the 3.2 API and parsing responses; such articles enumerate query parameters, feature flags, and request formats, which are concrete integration details. |
| [Call the Multimodal embeddings APIs](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/image-retrieval) | integrations | 0.70 | Describes using the image retrieval API, including vectorization behavior and likely request parameters and options for the 2024-02-01 API version; this is concrete integration/config detail. |
| [Call the Read API](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-read-api) | integrations | 0.70 | How-to for calling the Read v3.2 API that typically includes request/response schemas, operation IDs, query/body parameters, and configuration options (like language, pages, features) that are product-specific integration details beyond generic HTTP usage. |
| [Domain-specific content](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-detecting-domain-content) | integrations | 0.70 | Describes using Models/<model>/Analyze API and shows sample JSON; includes specific endpoint patterns and response schema, which are product-specific integration details. |
| [Image categorization](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-categorizing-images) | limits-quotas | 0.70 | States there are 86 categories vs thousands of tags; this is a specific numeric taxonomy limit and thus a limits-quotas style capability constraint. |
| [Migrate to v3.x of the Read OCR container](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/read-container-migration-guide) | decision-making | 0.70 | Migration guide from v2 to v3.x containers will describe breaking changes, configuration/behavior differences, and recommended migration paths, providing concrete guidance for choosing and moving to the newer container version. |
| [Adult content detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-detecting-adult-content) | limits-quotas | 0.65 | Mentions content flags with scores between zero and one; this is a specific numeric scoring range that defines how results are interpreted, fitting limits/quotas. |
| [Analyze videos in real time](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/analyze-video) | integrations | 0.65 | Shows how to analyze frames from a live video stream using the API; likely includes specific API usage patterns and parameters for streaming scenarios, which are integration patterns. |
| [Call the Analyze API](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-analyze-image-40) | integrations | 0.65 | How-to for calling the API and configuring behavior; these pages usually list request parameters, allowed values, and example payloads, which are product-specific integration details. |
| [Configure a storage account](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/blob-storage-search) | configuration | 0.65 | Describes how to configure a storage account for the Search photos with image retrieval scenario, including subscription/region requirements and likely container or access settings; this is product-specific configuration guidance rather than a generic tutorial. |
| [Install and run containers](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/computer-vision-how-to-install-containers) | deployment | 0.65 | Container install/run article typically documents container image names, supported platforms, required ports, and run constraints specific to this product, which are deployment-focused details for running the Read OCR container on-premises. |
| [OCR quickstart](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/client-library) | integrations | 0.65 | Quickstart for OCR via client libraries; such pages include concrete API calls, parameters, and usage patterns specific to this service, which are integration details. |
| [Object detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-object-detection) | limits-quotas | 0.65 | Title mentions usage and limits; object detection concept pages often include constraints like max objects or image size, which are numeric service limits. |
| [Object detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-object-detection-40) | limits-quotas | 0.65 | Title explicitly mentions usage and limits; such pages typically include constraints like max objects per image or size limits, which are numeric service limits. |
| [People detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-people-detection) | limits-quotas | 0.65 | Concepts plus explicit mention of usage and limits; people-detection pages typically include constraints like supported scenarios and possibly max detections, which are product-specific limits. |
| [Upgrade from Read 2.x to Read 3.x](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/upgrade-api-versions) | decision-making | 0.65 | Migration guide between API versions usually includes side‑by‑side comparisons of operations/parameters, deprecations, and behavior changes to help decide how and when to move from v2.x to v3.0, which fits version-selection and migration decision guidance. |

## Unclassified Pages

| TOC Title | Confidence | Reason |
|-----------|------------|--------|
| [Smart-cropped thumbnails](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-generating-thumbnails) | 0.45 | Conceptual smart-cropped thumbnails description and algorithm overview; summary does not clearly indicate numeric limits or configuration tables, so it falls short of the strict expert-knowledge criteria. |
| [Color scheme detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-detecting-color-schemes) | 0.35 | Conceptual color scheme detection description; summary does not indicate numeric limits or detailed configuration parameters. |
| [Face detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-detecting-faces) | 0.35 | Conceptual face detection description and policy notes; no explicit numeric limits or configuration parameter tables indicated. |
| [Image captions](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-describe-images-40) | 0.35 | Concepts for image captions and dense captions; mostly descriptive of behavior, not detailed configuration or limits. |
| [Image descriptions](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-describing-images) | 0.35 | Conceptual description of image descriptions and confidence scores; no explicit numeric limits or configuration parameters. |
| [Optical Character Recognition](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-ocr) | 0.35 | Conceptual OCR description and positioning vs Document Intelligence; no clear evidence of numeric limits or detailed configuration parameters. |
| [Brand detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-brand-detection) | 0.30 | Conceptual description of brand detection; summary does not indicate numeric limits, configuration parameters, or decision matrices. |
| [Generate a smart-cropped thumbnail](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/generate-thumbnail) | 0.30 | How-to guide for generating smart-cropped thumbnails; summary indicates basic usage (specify height/width) but no visible expert-level limits, configs, or troubleshooting mappings. |
| [Image tagging](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-tag-images-40) | 0.30 | Conceptual explanation of content tags; no indication of numeric limits, configuration tables, or decision matrices. |
| [Image tagging](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-tagging-images) | 0.30 | Conceptual content tags description; lacks numeric limits, configuration tables, or decision matrices. |
| [Image type detection](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-detecting-image-types) | 0.30 | Conceptual image type detection explanation; no numeric limits or configuration tables suggested. |
| [Multimodal embeddings](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-image-retrieval) | 0.30 | Conceptual explanation of multimodal embeddings and image retrieval; focuses on theory and benefits, not on concrete limits, configuration parameters, or troubleshooting details. |
| [Overview](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/sdk/overview-sdk) | 0.30 | SDK overview and breaking changes note, but summary does not show detailed parameter tables, config values, or error codes; appears to be conceptual/tour content. |
| [Image Analysis overview](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis) | 0.25 | Service overview for Image Analysis 4.0; describes capabilities and deprecation but not specific limits, configs, or decision matrices. |
| [OCR overview](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-ocr) | 0.25 | High-level OCR overview and deprecation warning; lacks evidence of numeric limits, configuration parameters, or decision matrices. |
| [Version 3.2 quickstart](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library) | 0.25 | Quickstart for tagging images; primarily tutorial code and basic configuration, not a reference of expert-only parameters or limits. |
| [Version 4.0 quickstart](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40) | 0.25 | Quickstart for Image Analysis 4.0; focuses on basic usage, not on exhaustive configuration, limits, or troubleshooting mappings. |
| [Azure Vision FAQ](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/faq) | 0.20 | FAQ page description is generic and does not indicate presence of specific limits, configuration parameters, error codes, or other detailed product-specific data; likely high-level Q&A without the expert-knowledge patterns required for any sub-skill type. |
| [Call the Background removal API (preview)](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/background-removal) | 0.20 | How-to/tutorial style description of a now-retired background removal feature; summary shows no specific configuration parameters, limits, or error-code-based troubleshooting. |
| [Generate alt text for images](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/use-case-alt-text) | 0.20 | Use-case/overview for generating alt text; content is conceptual and accessibility-focused without specific quotas, configs, error mappings, or SDK parameters. |
| [Install the SDK](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/sdk/install-sdk) | 0.20 | Install guide for SDK; typically step-by-step commands without comprehensive configuration option tables or product-specific limits. |
| [Smart-cropped thumbnails](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-generate-thumbnails-40) | 0.20 | Concepts page explaining thumbnails and smart cropping; appears conceptual without detailed configuration tables, limits, or product-specific best-practice guidance. |
| [What is Azure Vision?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview) | 0.20 | High-level overview of Azure Vision product categories and deprecation notice; no detailed limits, configuration parameters, error codes, or product-specific patterns. |
| [Background removal (preview)](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-background-removal) | 0.10 | Conceptual/retirement notice for background removal and Segment API; summary does not show detailed configuration, limits, or error-code-based troubleshooting. |
| [What's new](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/whats-new) | 0.10 | What's new/change log content; mostly release notes and marketing-style updates without structured limits, configs, or troubleshooting mappings. |
