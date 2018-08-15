flow

![qa-feedback-](https://user-images.githubusercontent.com/322486/44137620-a535a592-a0a3-11e8-922a-6ceeeb7b55c1.png)


markdown floatchart graph：

```
graph TB
start[Feedback issue 发出] --> split
start[QA issue 发出] --> split[issue 分拆 ben7th]
	split --> flow{分流判断 ben7th}
	flow --是 bug--> LabelBug>label: bug]
	flow --需要产品判断--> LabelToProd>label: to 产品]
    	LabelToProd --> prodReply{产品判断 akaenle}
    		prodReply --另外排期--> LabelFuture>label: Future Version]
    		prodReply --不调整--> LabelWontfix>label: wontfix]
    		LabelFuture --> end2((结束))
    		LabelWontfix --> end3((结束))
    		prodReply --有临时调整意见--> prodReplyIssue[产品意见回复]
    		prodReplyIssue --> flow
	flow --什么都不是--> LabelInvalid>label: Invalid]
		LabelInvalid --> end1((结束))

LabelBug --> repeat{尝试复现 ben7th}
repeat --不能复现--> deepRepeat{运维配合复现 fushang318}
deepRepeat --不能复现--> fromSource{从来源追溯 ben7th}
fromSource --不能复现--> problemWiki[整理到遗留问题清单 ben7th]
	problemWiki --> end4((结束))
	

fromSource --明确原因--> labelAccepted
repeat --可以复现--> labelAccepted>label: Accepted]
deepRepeat --可以复现--> labelAccepted
labelAccepted --> solveAdvice[提出修复建议 ben7th]
solveAdvice --方法明确--> doSolve[修复] 
	doSolve --> frontEnd[前端修复 ben7th]
	doSolve --> backEnd[后端修复 sinchb]
    frontEnd --> merge[修复合并发 changelog ben7th]
    backEnd --> merge
    	merge --> labelResolved>label: resolved]
    	labelResolved --> end5((结束))
solveAdvice --需要调研--> research{调研}
	research --有方案--> doSolve
	research --技术受限--> techDoubt
solveAdvice --技术受限--> techDoubt[整理到技术疑难清单]
techDoubt --> end6((结束))

classDef label fill:#ffb611,stroke-width:1px,stroke:#333;
classDef ends fill:#ccc;
class LabelBug,LabelToProd,labelAccepted,LabelInvalid,LabelFuture,LabelWontfix,labelResolved label
class end1,end2,end3,end4,end5,end6 ends
```