---
title: "S3 images, audio and Polly"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
translationKey: "workshop-5-4-2"
---

### Application media
The **wordmotion-topic-images** S3 bucket stores images under **topic-images/** and MP3 files under **vocabulary-audio/**. The backend issues download URLs valid for **15 minutes**; browsers retrieve media directly from S3.

Open **S3 → Buckets → wordmotion-topic-images → Objects**. Capture real application objects in both prefixes and their relevant format/size details. The experimental **audio/** prefix is not evidence of the application's audio flow.

{{< workshop-image file="5.4.2-s3-objects.png" alt="Application images and MP3 files in S3" caption="Figure 5.4.2.1. Application images and MP3 files in S3" >}}

The backend uploads images/MP3 files to S3 in the same Region through **alphabet-lab-s3-gateway**, using the S3 prefix-list route in **alphabet-lab-public-rt**. Browsers receive presigned URLs and download files directly from S3, without traversing the VPC gateway endpoint.

### Integrated pronunciation
The backend uses Polly with the **Joanna** voice, **Standard** engine and **MP3** output for English pronunciation. Generated files are stored in S3 and reused when a learner selects the audio icon.

Evidence includes the voice/engine settings in the delivered code and an existing learning/game screen with its audio control. An existing MP3 request in browser Network can support this; redact its signed query and do not share a live download URL.

{{< workshop-image file="5.4.2-polly.png" alt="Polly settings and pronunciation in the product" caption="Figure 5.4.2.2. Polly settings and pronunciation in the product" >}}

### Role in the product
Polly provides pronunciation and S3 delivers the generated files. Playback uses the media associated with the vocabulary item. Screenshots demonstrate integration and storage; actual pronunciation checks should reflect the team's recorded test results.
