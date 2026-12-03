---
title: "AI Prompt Audience Record - Bulk"
ms.service: bing-ads
ms.subservice: bulk-api
ms.topic: "article"
author: jonmeyers
ms.author: jonmeyers
ms.date: 12/03/2026
description: Describes the AI Prompt Audience fields in a Bulk file.
dev_langs:
  - csharp
---
# AI Prompt Audience Record - Bulk
Defines an AI prompt audience that can be downloaded and deleted in a bulk file.

An AI prompt audience is an audience that Microsoft Advertising generates from a text prompt, for example, "People interested in outdoor adventures". This record maps to the [AIPromptAudience](../campaign-management-service/aipromptaudience.md) object in the Campaign Management service.

> [!NOTE]
> You cannot add or update an AI prompt audience using the Bulk API or the Campaign Management service. Only download and delete are supported. The audience must already exist in the account.

You can associate an existing AI prompt audience with an ad group in an *Audience* campaign using an [Ad Group AI Prompt Association](ad-group-ai-prompt-association.md) record. For *ObjectiveBased* campaigns, use a [Campaign AI Prompt Association](campaign-ai-prompt-association.md) record to target the audience or a [Campaign Negative AI Prompt Association](campaign-negative-ai-prompt-association.md) record to exclude it. Ad group level AI prompt audience exclusions are not supported.

> [!TIP]
> For an overview and more information about audiences, see the [Audience APIs](../guides/universal-event-tracking.md#audience) technical guide.

You can download all *AI Prompt Audience* records in the account by including the [DownloadEntity](downloadentity.md) value of *AIPromptAudiences* in the [DownloadCampaignsByAccountIds](downloadcampaignsbyaccountids.md) or [DownloadCampaignsByCampaignIds](downloadcampaignsbycampaignids.md) service request. Additionally the download request must include the [EntityData](datascope.md#entitydata) scope. For more details about the Bulk service including best practices, see [Bulk Download and Upload](../guides/bulk-download-upload.md).

The following Bulk CSV example shows a downloaded AI Prompt Audience record. The *Membership Duration* field is empty because it does not apply to AI prompt audiences.

```csv
Type,Status,Id,Parent Id,Client Id,Modified Time,Name,Membership Duration,Scope,Audience,Prompt
Format Version,,,,,,6.0,,,,
AI Prompt Audience,Active,AudienceIdHere,AccountIdHere,,,,,Account,My AI Audience,People interested in outdoor adventures
```

To delete an audience, upload an AI Prompt Audience record with its [Id](#id) and [Status](#status) set to *Deleted*.

If you are using the [Bing Ads SDKs](../guides/client-libraries.md) for .NET, Java, or Python, you can save time using the [BulkServiceManager](../guides/sdk-bulk-service-manager.md) to upload and download the *BulkAIPromptAudience* object, instead of calling the service operations directly and writing custom code to parse each field in the bulk file.

The following C# example deletes an existing AI prompt audience.

```csharp
var uploadEntities = new List<BulkEntity>();

var bulkAIPromptAudience = new BulkAIPromptAudience
{
    ClientId = "ClientIdGoesHere",
    AIPromptAudience = new AIPromptAudience
    {
        Id = aiAudienceIdKey
    },
    Status = Status.Deleted
};

uploadEntities.Add(bulkAIPromptAudience);

var entityUploadParameters = new EntityUploadParameters
{
    Entities = uploadEntities,
    ResponseMode = ResponseMode.ErrorsAndResults,
    ResultFileDirectory = FileDirectory,
    ResultFileName = DownloadFileName,
    OverwriteResultFile = true
};

var uploadResultEntities =
    (await BulkServiceManager.UploadEntitiesAsync(entityUploadParameters)).ToList();
```

When you upload with *ResponseMode* set to *ErrorsAndResults*, check the result record for errors. A successful deletion returns the record with *Status* set to *Deleted* and no errors.

For an *AI Prompt Audience* record, the following attribute fields are available in the [Bulk File Schema](bulk-file-schema.md).

- [Audience](#audience)
- [Audience Network Size](#audiencenetworksize)
- [Audience Search Size](#audiencesearchsize)
- [Client Id](#clientid)
- [Id](#id)
- [Membership Duration](#membershipduration)
- [Modified Time](#modifiedtime)
- [Parent Id](#parentid)
- [Prompt](#prompt)
- [Scope](#scope)
- [Status](#status)

## <a name="audience"></a>Audience
The name of the AI prompt audience.

The name can contain a maximum of 128 characters.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="audiencenetworksize"></a>Audience Network Size
The total number of people who are active members of this audience in the Audience network. This gives you an idea of how many Audience network users you can target.

The audience needs to have at least 300 people before Microsoft Advertising will use it for optimizations.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="audiencesearchsize"></a>Audience Search Size
The total number of people who are active members of this audience in the Search network. This gives you an idea of how many search users you can target.

The audience needs to have at least 300 people before Microsoft Advertising will use it for optimizations.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="clientid"></a>Client Id
Used to associate records in the bulk upload file with records in the results file. The value of this field is not used or stored by the server; it is simply copied from the uploaded record to the corresponding result record. It may be any valid string up to 100 characters in length.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="id"></a>Id
The system-generated identifier of the AI prompt audience.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only and Required

## <a name="membershipduration"></a>Membership Duration
Not applicable to AI prompt audiences. This field is empty in a Bulk file. The corresponding *MembershipDuration* property is null when you request the audience using the Campaign Management service.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="modifiedtime"></a>Modified Time
The date and time that the entity was last updated. The value is in Coordinated Universal Time (UTC).

> [!NOTE]
> The date and time value reflects the date and time at the server, not the client. For information about the format of the date and time, see the dateTime entry in [Primitive XML Data Types](https://go.microsoft.com/fwlink/?linkid=859198).

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="parentid"></a>Parent Id
The system-generated identifier of the account that owns the AI prompt audience.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="prompt"></a>Prompt
The original text prompt that describes the audience, for example, "People interested in outdoor adventures".

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="scope"></a>Scope
Scope defines which accounts can use this AI prompt audience. The only supported scope is *Account*. The audience can be associated with supported campaigns and ad groups in the account identified by [Parent Id](#parentid). Customer sharing is not supported.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Read-only

## <a name="status"></a>Status
The AI prompt audience status.

Possible values are *Active* or *Deleted*.

**Add:** Not supported  
**Update:** Not supported  
**Delete:** Required. The Status must be set to *Deleted*.
