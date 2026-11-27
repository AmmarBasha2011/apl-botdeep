# مكتبة botdeep للغة APL

كلمات عربية للغة APL تلف telegram.constants, telegram.ext.filters, telegram.helpers.

## التثبيت

```
عمار مكتبة تحميل botdeep
```

أو من داخل مشروعك:

```apl
استورد botdeep
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها telegram.constants، telegram.ext.filters، telegram.helpers، فلازم تكون متسطبة:

```
pip install telegram.constants telegram.ext.filters telegram.helpers
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `Revenue_Withdrawal_حالة_نوع` | `telegram.constants.RevenueWithdrawalStateType` | دالة |
| `constants_أخير` | `telegram.constants.Final` | دالة |
| `constants_تفاعل_نوع` | `telegram.constants.ReactionType` | دالة |
| `constants_صحيح_تعداد` | `telegram.constants.IntEnum` | دالة |
| `constants_قناع_موضع` | `telegram.constants.MaskPosition` | دالة |
| `constants_معاملة_Partner_مستخدم` | `telegram.constants.TransactionPartnerUser` | دالة |
| `constants_نص_تعداد` | `telegram.constants.StringEnum` | دالة |
| `constants_هدية_حد` | `telegram.constants.GiveawayLimit` | دالة |
| `mention_مرشّح` | `telegram.ext.filters.Mention.filter` | دالة |
| `menu_زر_نوع` | `telegram.constants.MenuButtonType` | دالة |
| `nanostar_حد` | `telegram.constants.NanostarLimit` | دالة |
| `owned_هدية_نوع` | `telegram.constants.OwnedGiftType` | دالة |
| `personal_محادثة_رسائل_حد` | `telegram.constants.PersonalChatMessagesLimit` | دالة |
| `polling_حد` | `telegram.constants.PollingLimit` | دالة |
| `profile_نبرة_لون` | `telegram.constants.ProfileAccentColor` | دالة |
| `successful_دفع` | `telegram.ext.filters.SuccessfulPayment` | دالة |
| `successful_دفع_مرشّح` | `telegram.ext.filters.SuccessfulPayment.filter` | دالة |
| `via_بوت` | `telegram.ext.filters.ViaBot` | دالة |
| `أضف_usernames` | `telegram.ext.filters.Chat.add_usernames` | دالة |
| `أضف_بوت_معرفات` | `telegram.ext.filters.ViaBot.add_bot_ids` | دالة |
| `أضف_محادثة_معرفات` | `telegram.ext.filters.Chat.add_chat_ids` | دالة |
| `أضف_مستخدم_معرفات` | `telegram.ext.filters.User.add_user_ids` | دالة |
| `أعمال_حد` | `telegram.constants.BusinessLimit` | دالة |
| `أمر_مرشّح` | `telegram.ext.filters.Command.filter` | دالة |
| `إدخال_profile_صورة_نوع` | `telegram.constants.InputProfilePhotoType` | دالة |
| `إدخال_تحقق_حد` | `telegram.constants.InputChecklistLimit` | دالة |
| `إدخال_قصة_محتوى_حد` | `telegram.constants.InputStoryContentLimit` | دالة |
| `إدخال_قصة_محتوى_نوع` | `telegram.constants.InputStoryContentType` | دالة |
| `إدخال_مدفوع_وسائط_نوع` | `telegram.constants.InputPaidMediaType` | دالة |
| `إدخال_وسائط_نوع` | `telegram.constants.InputMediaType` | دالة |
| `اتصال_حد` | `telegram.constants.ContactLimit` | دالة |
| `استطلاع_حد` | `telegram.constants.PollLimit` | دالة |
| `استطلاع_نوع` | `telegram.constants.PollType` | دالة |
| `بوت_BASKETBALL` | `telegram.ext.filters.Dice.Basketball` | دالة |
| `بوت_BOWLING` | `telegram.ext.filters.Dice.Bowling` | دالة |
| `بوت_DARTS` | `telegram.ext.filters.Dice.Darts` | دالة |
| `بوت_FOOTBALL` | `telegram.ext.filters.Dice.Football` | دالة |
| `بوت_mention` | `telegram.ext.filters.Mention` | دالة |
| `بوت_nanostar` | `telegram.constants.Nanostar` | دالة |
| `بوت_usernames` | `telegram.ext.filters.Chat.usernames` | دالة |
| `بوت_أمر_حد` | `telegram.constants.BotCommandLimit` | دالة |
| `بوت_أمر_نطاق_نوع` | `telegram.constants.BotCommandScopeType` | دالة |
| `بوت_اسم_حد` | `telegram.constants.BotNameLimit` | دالة |
| `بوت_معرفات` | `telegram.ext.filters.ViaBot.bot_ids` | دالة |
| `بوت_نرد` | `telegram.ext.filters.Dice.Dice` | دالة |
| `بوت_وصف_حد` | `telegram.constants.BotDescriptionLimit` | دالة |
| `بولك_اطلب_حد` | `telegram.constants.BulkRequestLimit` | دالة |
| `تحقق_حد` | `telegram.constants.VerifyLimit` | دالة |
| `تحقق_حدّث` | `telegram.ext.filters.BaseFilter.check_update` | دالة |
| `تعبير_رسومي_ملصق_حد` | `telegram.constants.CustomEmojiStickerLimit` | دالة |
| `تعليق_كيان` | `telegram.ext.filters.CaptionEntity` | دالة |
| `تعليق_كيان_مرشّح` | `telegram.ext.filters.CaptionEntity.filter` | دالة |
| `تعليق_مرشّح` | `telegram.ext.filters.Caption.filter` | دالة |
| `تعليق_نمطي` | `telegram.ext.filters.CaptionRegex` | دالة |
| `تعليق_نمطي_مرشّح` | `telegram.ext.filters.CaptionRegex.filter` | دالة |
| `تفاعل_رسومي` | `telegram.constants.ReactionEmoji` | دالة |
| `حالة_حدّث` | `telegram.ext.filters.StatusUpdate` | دالة |
| `حدّث_مرشّح` | `telegram.ext.filters.UpdateFilter` | دالة |
| `حدّث_مرشّح_تحقق_حدّث` | `telegram.ext.filters.UpdateFilter.check_update` | دالة |
| `حدّث_مرشّح_مرشّح` | `telegram.ext.filters.UpdateFilter.filter` | دالة |
| `حدّث_نوع` | `telegram.constants.UpdateType` | دالة |
| `حذف_usernames` | `telegram.ext.filters.Chat.remove_usernames` | دالة |
| `حذف_بوت_معرفات` | `telegram.ext.filters.ViaBot.remove_bot_ids` | دالة |
| `حذف_محادثة_معرفات` | `telegram.ext.filters.Chat.remove_chat_ids` | دالة |
| `حذف_مستخدم_معرفات` | `telegram.ext.filters.User.remove_user_ids` | دالة |
| `حلل_المستخدم` | `telegram.ext.filters.parse_username` | دالة |
| `حلل_محادثة_معرف` | `telegram.ext.filters.parse_chat_id` | دالة |
| `حلل_وضع` | `telegram.constants.ParseMode` | دالة |
| `خانة_جهاز` | `telegram.ext.filters.Dice.SlotMachine` | دالة |
| `خلفية_املأ_حد` | `telegram.constants.BackgroundFillLimit` | دالة |
| `خلفية_املأ_نوع` | `telegram.constants.BackgroundFillType` | دالة |
| `خلفية_نوع_حد` | `telegram.constants.BackgroundTypeLimit` | دالة |
| `خلفية_نوع_نوع` | `telegram.constants.BackgroundTypeType` | دالة |
| `رد_حد` | `telegram.constants.ReplyLimit` | دالة |
| `رسالة_كيان_تاريخ_وقت_تنسيقات` | `telegram.constants.MessageEntityDateTimeFormats` | دالة |
| `رسالة_كيان_نوع` | `telegram.constants.MessageEntityType` | دالة |
| `رسالة_مرشّح` | `telegram.ext.filters.MessageFilter` | دالة |
| `رسالة_مرشّح_مرشّح` | `telegram.ext.filters.MessageFilter.filter` | دالة |
| `رسالة_مرفق_نوع` | `telegram.constants.MessageAttachmentType` | دالة |
| `رسالة_منشأ_نوع` | `telegram.constants.MessageOriginType` | دالة |
| `عائم_تعداد` | `telegram.constants.FloatEnum` | دالة |
| `فاتورة_حد` | `telegram.constants.InvoiceLimit` | دالة |
| `فريد_هدية_معلومة_منشأ` | `telegram.constants.UniqueGiftInfoOrigin` | دالة |
| `فريد_هدية_نموذج_rarity` | `telegram.constants.UniqueGiftModelRarity` | دالة |
| `فلوود_حد` | `telegram.constants.FloodLimit` | دالة |
| `قاعدة_إدخال_وسائط_نوع` | `telegram.constants.BaseInputMediaType` | دالة |
| `قصة_Area_موضع_حد` | `telegram.constants.StoryAreaPositionLimit` | دالة |
| `قصة_Area_نوع_حد` | `telegram.constants.StoryAreaTypeLimit` | دالة |
| `قصة_Area_نوع_نوع` | `telegram.constants.StoryAreaTypeType` | دالة |
| `قصة_حد` | `telegram.constants.StoryLimit` | دالة |
| `كيان_مرشّح` | `telegram.ext.filters.Entity.filter` | دالة |
| `لغة_مرشّح` | `telegram.ext.filters.Language.filter` | دالة |
| `محادثة_ID` | `telegram.constants.ChatID` | دالة |
| `محادثة_إجراء` | `telegram.constants.ChatAction` | دالة |
| `محادثة_ادعُ_رابط_حد` | `telegram.constants.ChatInviteLinkLimit` | دالة |
| `محادثة_اسم` | `telegram.ext.filters.Chat.name` | دالة |
| `محادثة_اشتراك_حد` | `telegram.constants.ChatSubscriptionLimit` | دالة |
| `محادثة_تعزيز_سووركيس` | `telegram.constants.ChatBoostSources` | دالة |
| `محادثة_حد` | `telegram.constants.ChatLimit` | دالة |
| `محادثة_صورة_حجم` | `telegram.constants.ChatPhotoSize` | دالة |
| `محادثة_عضو_حالة` | `telegram.constants.ChatMemberStatus` | دالة |
| `محادثة_مرشّح` | `telegram.ext.filters.Chat.filter` | دالة |
| `محادثة_معرفات` | `telegram.ext.filters.Chat.chat_ids` | دالة |
| `محادثة_نوع` | `telegram.constants.ChatType` | دالة |
| `مدفوع_وسائط_نوع` | `telegram.constants.PaidMediaType` | دالة |
| `مرسل_محادثة` | `telegram.ext.filters.SenderChat` | دالة |
| `مرسل_محادثة_أضف_محادثة_معرفات` | `telegram.ext.filters.SenderChat.add_chat_ids` | دالة |
| `مرسل_محادثة_حذف_محادثة_معرفات` | `telegram.ext.filters.SenderChat.remove_chat_ids` | دالة |
| `مرشّح_بيانات_قاموس` | `telegram.ext.filters.FilterDataDict` | دالة |
| `مرشّحات_أمر` | `telegram.ext.filters.Command` | دالة |
| `مرشّحات_بلا_أرجع` | `telegram.ext.filters.NoReturn` | دالة |
| `مرشّحات_تعليق` | `telegram.ext.filters.Caption` | دالة |
| `مرشّحات_حدّث_نوع` | `telegram.ext.filters.UpdateType` | دالة |
| `مرشّحات_قاعدة_مرشّح` | `telegram.ext.filters.BaseFilter` | دالة |
| `مرشّحات_كيان` | `telegram.ext.filters.Entity` | دالة |
| `مرشّحات_لغة` | `telegram.ext.filters.Language` | دالة |
| `مرشّحات_محادثة` | `telegram.ext.filters.Chat` | دالة |
| `مرشّحات_محادثة_نوع` | `telegram.ext.filters.ChatType` | دالة |
| `مرشّحات_مستخدم` | `telegram.ext.filters.User` | دالة |
| `مرشّحات_مستند` | `telegram.ext.filters.Document` | دالة |
| `مرشّحات_ملصق` | `telegram.ext.filters.Sticker` | دالة |
| `مرشّحات_نرد` | `telegram.ext.filters.Dice` | دالة |
| `مرشّحات_نص` | `telegram.ext.filters.Text` | دالة |
| `مرشّحات_نمطي` | `telegram.ext.filters.Regex` | دالة |
| `مستخدم_profile_audios_حد` | `telegram.constants.UserProfileAudiosLimit` | دالة |
| `مستخدم_profile_صور_حد` | `telegram.constants.UserProfilePhotosLimit` | دالة |
| `مستخدم_معرفات` | `telegram.ext.filters.User.user_ids` | دالة |
| `مستند_MIME_نوع` | `telegram.ext.filters.Document.MimeType` | دالة |
| `مستند_فئة` | `telegram.ext.filters.Document.Category` | دالة |
| `مضمّن_استعلام_results_زر_حد` | `telegram.constants.InlineQueryResultsButtonLimit` | دالة |
| `مضمّن_استعلام_حد` | `telegram.constants.InlineQueryLimit` | دالة |
| `مضمّن_استعلام_نتيجة_حد` | `telegram.constants.InlineQueryResultLimit` | دالة |
| `مضمّن_استعلام_نتيجة_نوع` | `telegram.constants.InlineQueryResultType` | دالة |
| `مضمّن_مفاتيح_ترميز_حد` | `telegram.constants.InlineKeyboardMarkupLimit` | دالة |
| `مضمّن_مفاتيح_زر_حد` | `telegram.constants.InlineKeyboardButtonLimit` | دالة |
| `معاملة_Partner_نوع` | `telegram.constants.TransactionPartnerType` | دالة |
| `مفاتيح_زر_اطلب_مستخدمون_حد` | `telegram.constants.KeyboardButtonRequestUsersLimit` | دالة |
| `مفاتيح_زر_نمط` | `telegram.constants.KeyboardButtonStyle` | دالة |
| `مقترح_انشر` | `telegram.constants.SuggestedPost` | دالة |
| `مقترح_انشر_refunded` | `telegram.constants.SuggestedPostRefunded` | دالة |
| `مقترح_انشر_معلومة_حالة` | `telegram.constants.SuggestedPostInfoState` | دالة |
| `ملصق_تنسيق` | `telegram.constants.StickerFormat` | دالة |
| `ملصق_حد` | `telegram.constants.StickerLimit` | دالة |
| `ملصق_عيّن_حد` | `telegram.constants.StickerSetLimit` | دالة |
| `ملصق_نوع` | `telegram.constants.StickerType` | دالة |
| `ملف_امتداد` | `telegram.ext.filters.Document.FileExtension` | دالة |
| `ملف_حجم_حد` | `telegram.constants.FileSizeLimit` | دالة |
| `مميّز_اشتراك` | `telegram.constants.PremiumSubscription` | دالة |
| `منتدى_أيقونة_لون` | `telegram.constants.ForumIconColor` | دالة |
| `منتدى_موضوع_حد` | `telegram.constants.ForumTopicLimit` | دالة |
| `موضع_حد` | `telegram.constants.LocationLimit` | دالة |
| `مُحوَّل_من` | `telegram.ext.filters.ForwardedFrom` | دالة |
| `مُحوَّل_من_أضف_محادثة_معرفات` | `telegram.ext.filters.ForwardedFrom.add_chat_ids` | دالة |
| `مُحوَّل_من_حذف_محادثة_معرفات` | `telegram.ext.filters.ForwardedFrom.remove_chat_ids` | دالة |
| `مُدار_بوت_الوصول_حد` | `telegram.constants.ManagedBotAccessLimit` | دالة |
| `نبرة_لون` | `telegram.constants.AccentColor` | دالة |
| `نجمة_معاملات_حد` | `telegram.constants.StarTransactionsLimit` | دالة |
| `نداء_استعلام_حد` | `telegram.constants.CallbackQueryLimit` | دالة |
| `نرد_حد` | `telegram.constants.DiceLimit` | دالة |
| `نرد_رسومي` | `telegram.constants.DiceEmoji` | دالة |
| `نرد_مرشّح` | `telegram.ext.filters.Dice.filter` | دالة |
| `نص_اسم` | `telegram.ext.filters.Text.name` | دالة |
| `نص_بيانات_مرشّح` | `telegram.ext.filters.Text.data_filter` | دالة |
| `نص_تحقق_حدّث` | `telegram.ext.filters.Text.check_update` | دالة |
| `نص_مرشّح` | `telegram.ext.filters.Text.filter` | دالة |
| `نمطي_مرشّح` | `telegram.ext.filters.Regex.filter` | دالة |
| `هدية_حد` | `telegram.constants.GiftLimit` | دالة |
| `هيلبيرس_رسالة_حد` | `telegram.helpers.MessageLimit` | دالة |
| `هيلبيرس_رسالة_نوع` | `telegram.helpers.MessageType` | دالة |
| `وسائط_مجموعة_حد` | `telegram.constants.MediaGroupLimit` | دالة |
| `وسم_حد` | `telegram.constants.TagLimit` | دالة |
| `ويب_حد` | `telegram.constants.WebhookLimit` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `botdeep_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي telegram.constants، telegram.ext.filters، telegram.helpers، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
