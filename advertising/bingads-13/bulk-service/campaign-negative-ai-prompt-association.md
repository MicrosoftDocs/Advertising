---
title: "Campaign Negative AI Prompt Association Record - Bulk"
ms.service: bing-ads
ms.subservice: bulk-api
ms.topic: "article"
author: jonmeyers
ms.author: jonmeyers
ms.date: 12/03/2026
description: Describes the Campaign Negative AI Prompt Association fields in a Bulk file.
dev_langs:
  - csharp
---
# Campaign Negative AI Prompt Association Record - Bulk
Defines a Campaign Negative AI Prompt Association that can be uploaded and downloaded in a bulk file. The association excludes the audience from the campaign rather than targeting it.

Campaign level AI prompt audience exclusions are supported only for *ObjectiveBased* campaigns. The [AI Prompt Audience](ai-prompt-audience.md) must already exist in the account. You cannot add or update an AI prompt audience using the Bulk API or the Campaign Management service. To get its Id, download AI Prompt Audience records or call [GetAudiencesByIds](../campaign-management-service/getaudiencesbyids.md).

Ad group level AI prompt audience exclusions are not supported. [Ad Group AI Prompt Association](ad-group-ai-prompt-association.md) records are positive only and supported only for *Audience* campaigns. To target an AI prompt audience at campaign level instead, use a [Campaign AI Prompt Association](campaign-ai-prompt-association.md) record.

Audience targets cannot be set at both campaign and ad group level. If you set any biddable campaign level audience criteria, then you cannot set any biddable ad group level audience criteria. Microsoft Advertising applies a union of campaign and ad group level audience exclusions, but AI prompt audience exclusions can be set only at campaign level.

> [!TIP]
> For an overview and more information about audiences, see the [Audience APIs](../guides/universal-event-tracking.md#audience) technical guide.

You can download all *Campaign Negative AI Prompt Association* records in the account by including the [DownloadEntity](downloadentity.md) value of *CampaignNegativeAIPromptAssociations* in the [DownloadCampaignsByAccountIds](downloadcampaignsbyaccountids.md) or [DownloadCampaignsByCampaignIds](downloadcampaignsbycampaignids.md) service request. Additionally the download request must include the [EntityData](datascope.md#entitydata) scope. For more details about the Bulk service including best practices, see [Bulk Download and Upload](../guides/bulk-download-upload.md).

The following Bulk CSV example would add a new Campaign Negative AI Prompt Association if valid [Parent Id](#parentid) and [Audience Id](#audienceid) values are provided. A negative Parent Id references a [Campaign](campaign.md) record that precedes the association in the same Bulk file. Leave *Bid Adjustment* empty because it does not apply to audience exclusions.

```csv
Type,Status,Id,Parent Id,Campaign,Ad Group,Client Id,Modified Time,Bid Adjustment,Name,Audience Id,Audience
Format Version,,,,,,,,,6.0,,
Campaign Negative AI Prompt Association,Active,,-1111,,,ClientIdGoesHere,,,,AIPromptAudienceIdHere,My AI Audience
```

If you are using the [Bing Ads SDKs](../guides/client-libraries.md) for .NET, Java, or Python, you can save time using the [BulkServiceManager](../guides/sdk-bulk-service-manager.md) to upload and download the *BulkCampaignNegativeAIPromptAssociation* object, instead of calling the service operations directly and writing custom code to parse each field in the bulk file.

```csharp
var uploadEntities = new List<BulkEntity>();

var bulkCampaignNegativeAIPromptAssociation = new BulkCampaignNegativeAIPromptAssociation
{
    NegativeCampaignCriterion = new NegativeCampaignCriterion
    {
        CampaignId = campaignIdKey,
        Criterion = new AudienceCriterion
        {
            AudienceId = aiAudienceIdKey
        },
        Id = null,
        Status = CampaignCriterionStatus.Active
    },
    CampaignName = null,
    ClientId = "ClientIdGoesHere",
    AudienceName = null
};

uploadEntities.Add(bulkCampaignNegativeAIPromptAssociation);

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

When you upload with *ResponseMode* set to *ErrorsAndResults*, check the result record for an assigned *Id*, *Status* set to *Active*, and no errors. To remove an exclusion later, upload its *Id* and campaign reference with *Status* set to *Deleted*. Exclusions cannot be paused.

For a *Campaign Negative AI Prompt Association* record, the following attribute fields are available in the [Bulk File Schema](bulk-file-schema.md).

- [Audience](#audience)
- [Audience Id](#audienceid)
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
The Microsoft Advertising identifier of the AI prompt audience excluded from the campaign.

This bulk field maps to the *Id* field of the [AI Prompt Audience](ai-prompt-audience.md) record.

**Add:** Read-only and Required for some use cases. You must either specify the [Audience](#audience) or [Audience Id](#audienceid) field. If you set the Audience Id field, you must specify an existing AI prompt audience identifier. Negative identifiers are not supported for this field because AI prompt audiences cannot be added in a Bulk file.  
**Update:** Read-only  
**Delete:** Read-only

## <a name="campaign"></a>Campaign
The name of the campaign that excludes the AI prompt audience.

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
The system-generated identifier for the association between a campaign and an AI prompt audience exclusion.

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
The system-generated identifier of the campaign that excludes the AI prompt audience.

This bulk field maps to the *Id* field of the [Campaign](campaign.md) record.

**Add:** Read-only and Required. You must either specify an existing campaign identifier, or specify a negative identifier that is equal to the *Id* field of the parent [Campaign](campaign.md) record. This is recommended if you are excluding an AI prompt audience from a new campaign in the same Bulk file. For more information, see [Bulk File Schema Reference Keys](bulk-file-schema.md#referencekeys).  
**Update:** Read-only and Required  
**Delete:** Read-only and Required

> [!NOTE]
> For add, update, and delete, you must specify either the [Parent Id](#parentid) or [Campaign](#campaign) field.

## <a name="status"></a>Status
The association status.

Possible values are *Active* or *Deleted*. *Paused* is not supported.

**Add:** Optional. The default status value is *Active*.  
**Update:** Optional  
**Delete:** Required. The Status must be set to *Deleted*.
