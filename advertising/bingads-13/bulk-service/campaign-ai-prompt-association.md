---
title: "Campaign AI Prompt Association Record - Bulk"
ms.service: bing-ads
ms.subservice: bulk-api
ms.topic: "article"
author: jonmeyers
ms.author: jonmeyers
ms.date: 12/03/2026
description: Describes the Campaign AI Prompt Association fields in a Bulk file.
dev_langs:
  - csharp
---
# Campaign AI Prompt Association Record - Bulk
Defines a Campaign AI Prompt Association that can be uploaded and downloaded in a bulk file.

Campaign level AI prompt audience associations are supported only for *ObjectiveBased* campaigns. The [AI Prompt Audience](ai-prompt-audience.md) must already exist in the account. You cannot add or update an AI prompt audience using the Bulk API or the Campaign Management service. To get its Id, download AI Prompt Audience records or call [GetAudiencesByIds](../campaign-management-service/getaudiencesbyids.md).

Audience targets cannot be set at both campaign and ad group level. If you set any biddable campaign level audience criteria, then you cannot set any biddable ad group level audience criteria. Microsoft Advertising applies a union of campaign and ad group level audience exclusions. For AI prompt audiences, exclusions are supported only at campaign level, using a [Campaign Negative AI Prompt Association](campaign-negative-ai-prompt-association.md) record. Ad group level targeting uses the separate [Ad Group AI Prompt Association](ad-group-ai-prompt-association.md) record and is supported only for *Audience* campaigns.

> [!TIP]
> For an overview and more information about audiences, see the [Audience APIs](../guides/universal-event-tracking.md#audience) technical guide.

You can download all *Campaign AI Prompt Association* records in the account by including the [DownloadEntity](downloadentity.md) value of *CampaignAIPromptAssociations* in the [DownloadCampaignsByAccountIds](downloadcampaignsbyaccountids.md) or [DownloadCampaignsByCampaignIds](downloadcampaignsbycampaignids.md) service request. Additionally the download request must include the [EntityData](datascope.md#entitydata) scope. For more details about the Bulk service including best practices, see [Bulk Download and Upload](../guides/bulk-download-upload.md).

The following Bulk CSV example would add a new Campaign AI Prompt Association if valid [Parent Id](#parentid) and [Audience Id](#audienceid) values are provided. A negative Parent Id references a [Campaign](campaign.md) record that precedes the association in the same Bulk file. Leave *Bid Adjustment* empty because it does not apply to campaign level AI prompt audience associations.

```csv
Type,Status,Id,Parent Id,Campaign,Ad Group,Client Id,Modified Time,Bid Adjustment,Name,Audience Id,Audience
Format Version,,,,,,,,,6.0,,
Campaign AI Prompt Association,Paused,,-1111,,,ClientIdGoesHere,,,,AIPromptAudienceIdHere,My AI Audience
```

If you are using the [Bing Ads SDKs](../guides/client-libraries.md) for .NET, Java, or Python, you can save time using the [BulkServiceManager](../guides/sdk-bulk-service-manager.md) to upload and download the *BulkCampaignAIPromptAssociation* object, instead of calling the service operations directly and writing custom code to parse each field in the bulk file.

```csharp
var uploadEntities = new List<BulkEntity>();

var bulkCampaignAIPromptAssociation = new BulkCampaignAIPromptAssociation
{
    BiddableCampaignCriterion = new BiddableCampaignCriterion
    {
        CampaignId = campaignIdKey,
        Criterion = new AudienceCriterion
        {
            AudienceId = aiAudienceIdKey
        },
        CriterionBid = null,
        Id = null,
        Status = CampaignCriterionStatus.Paused
    },
    CampaignName = null,
    ClientId = "ClientIdGoesHere",
    AudienceName = null
};

uploadEntities.Add(bulkCampaignAIPromptAssociation);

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

When you upload with *ResponseMode* set to *ErrorsAndResults*, check the result record for an assigned *Id*, the expected *Status*, and no errors. To pause or delete an association later, upload its *Id* and campaign reference with *Status* set to *Paused* or *Deleted*, respectively.

For a *Campaign AI Prompt Association* record, the following attribute fields are available in the [Bulk File Schema](bulk-file-schema.md).

- [Audience](#audience)
- [Audience Id](#audienceid)
- [Bid Adjustment](#bidadjustment)
- [Campaign](#campaign)
- [Client Id](#clientid)
- [Id](#id)
- [Modified Time](#modifiedtime)
- [Parent Id](#parentid)
- [Status](#status)

## <a name="audience"></a>Audience
The name of the AI prompt audience.

This bulk field maps to the *Audience* field of the [AI Prompt Audience](ai-prompt-audience.md) record.

**Add:** Read-only and Required for some use cases. You must either specify the [Audience](#audience) or [Audience Id](#audienceid) field. The audience must already exist. Because AI prompt audiences cannot be added in a Bulk file, this field cannot be used as a logical key to a new audience in the same file.  
**Update:** Read-only  
**Delete:** Read-only

## <a name="audienceid"></a>Audience Id
The Microsoft Advertising identifier of the AI prompt audience associated with the campaign.

This bulk field maps to the *Id* field of the [AI Prompt Audience](ai-prompt-audience.md) record.

**Add:** Read-only and Required for some use cases. You must either specify the [Audience](#audience) or [Audience Id](#audienceid) field. If you set the Audience Id field, you must specify an existing AI prompt audience identifier. Negative identifiers are not supported for this field because AI prompt audiences cannot be added in a Bulk file.  
**Update:** Read-only  
**Delete:** Read-only

## <a name="bidadjustment"></a>Bid Adjustment
Not applicable to campaign level AI prompt audience associations. Leave this field empty.

**Add:** Optional  
**Update:** Optional  
**Delete:** Read-only

## <a name="campaign"></a>Campaign
The name of the campaign that is associated with the AI prompt audience.

**Add:** Read-only and Required  
**Update:** Read-only and Required  
**Delete:** Read-only and Required

> [!NOTE]
> For add, update, and delete, you must specify either the [Parent Id](#parentid) or [Campaign](#campaign) field.

## <a name="clientid"></a>Client Id
Used to associate records in the bulk upload file with records in the results file. The value of this field is not used or stored by the server; it is simply copied from the uploaded record to the corresponding result record. It may be any valid string up to 100 characters in length.

**Add:** Optional  
**Update:** Optional  
**Delete:** Read-only

## <a name="id"></a>Id
The system-generated identifier for the association between a campaign and an AI prompt audience.

**Add:** Read-only  
**Update:** Read-only and Required  
**Delete:** Read-only and Required

## <a name="modifiedtime"></a>Modified Time
The date and time that the entity was last updated. The value is in Coordinated Universal Time (UTC).

> [!NOTE]
> The date and time value reflects the date and time at the server, not the client. For information about the format of the date and time, see the dateTime entry in [Primitive XML Data Types](https://go.microsoft.com/fwlink/?linkid=859198).

**Add:** Read-only  
**Update:** Read-only  
**Delete:** Read-only

## <a name="parentid"></a>Parent Id
The system-generated identifier of the campaign that is associated with the AI prompt audience.

This bulk field maps to the *Id* field of the [Campaign](campaign.md) record.

**Add:** Read-only and Required. You must either specify an existing campaign identifier, or specify a negative identifier that is equal to the *Id* field of the parent [Campaign](campaign.md) record. This is recommended if you are associating an AI prompt audience with a new campaign in the same Bulk file. For more information, see [Bulk File Schema Reference Keys](bulk-file-schema.md#referencekeys).  
**Update:** Read-only and Required  
**Delete:** Read-only and Required

> [!NOTE]
> For add, update, and delete, you must specify either the [Parent Id](#parentid) or [Campaign](#campaign) field.

## <a name="status"></a>Status
The association status.

Possible values are *Active*, *Paused*, or *Deleted*.

**Add:** Optional. The default status value is *Active*.  
**Update:** Optional  
**Delete:** Required. The Status must be set to *Deleted*.
