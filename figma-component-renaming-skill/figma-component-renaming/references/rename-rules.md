# Rename Rules Reference

## 1. Recommended naming conversions

| Before | After |
|---|---|
| 学科 | SubjectEntryCard |
| 做作业 | HomeworkEntryCard |
| 做练习 | PracticeEntryCard |
| 今日学习 | TodayStudyCard |
| 页面左侧 widget 区 | DesktopWidgetPanel |
| 跟我学 | LearnWithMeModule |
| 跟我写作业 | HomeworkWithMeModule |
| 跟我做练习 | PracticeWithMeModule |
| 跟我找资料 | ResourceLayerModule |

## 2. Variant conversion examples

| Before | After |
|---|---|
| Task=拍照讲题 | Task=PhotoQuestion |
| Task=作业批改 | Task=HomeworkCorrection |
| Task=作文辅导 | Task=EssayCoaching |
| Subject=数学 | Subject=Math |
| State=一张卡 | State=Single |
| State=两张卡 | State=Double |
| State=学完 | State=Completed |

## 3. Internal layer conversion examples

| Before | After |
|---|---|
| 上面标题 | Header |
| 下方按钮 | ActionRow |
| 左侧文案 | Copy |
| 标题 | Label/Title |
| 副标题 | Label/SubTitle |
| 标签 | Tag |
| 文本 | Label/Text |
| 右侧图标区 | IconArea |

## 4. Local takeover criteria

Use local takeover when all are true:
- remote source is read-only
- wrapper or module is already stable in samples
- the module will enter the formal callable set
- future naming cleanup would otherwise be blocked

## 5. Whitelist wording

### Formal callable whitelist
Use for components AI can directly instantiate when building a page.

### Support whitelist
Use for supporting pieces AI can reference when Core components are not enough.

### Sample-only set
Use for page samples, composition samples, and temporary layouts that must not be treated as formal components.

## 6. Common anti-patterns

- Renaming only the outer shell while leaving variant values in Chinese
- Renaming wrappers but not clarifying whether they are formal or sample-only
- Treating page screenshots as the source of component truth
- Scaling real components to force-fit a page validation
- Mixing parent-component and child-component plans in one answer
