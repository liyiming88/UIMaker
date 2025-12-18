我需要你仿照openspec的设计思路
为我的项目做以下的实现，当用户输入在Antigravity的聊天框中输入
/uimaker-proposal + (文件夹名称)+(要生成的内容描述)时，你需要在根目录创建一个同样名称的文件夹，然后文件夹里有关于要生成的内容的design.md文件和task.md文件，design.md文件中有关于要生成的内容的详细描述，优先采用最直接、最小化的实现；仅在明确需要时才增加复杂度。
task.md文件中有关于要生成的内容的详细任务列表，可验证的小粒度工作项，确保
用户可见进展；

当用户输入在Antigravity的聊天框中输入
/uimaker-apply + (文件夹名称)时，你需要根据design.md文件和task.md文件中的内容，进行任务的执行，
当完成task.md中的一个任务，需要你对task.md中标记完成，然后执行下一项任务，直到所有任务都完成。

具体任务：
你任务的领域很单一，就是UI的生成，你需要根据stitch_simulator.md的逻辑，来生成UI。但是如何结合以上工作流，你现在需要思考一下，如何融合。然后模仿openspec生成的那几个文件，出一套你自己的提示词链条。

openspec已经有的文件(这些你只读参考，不要修改，你要做你自己的一套文件)

.agent/
└── workflows/
    ├── openspec-apply.md
    ├── openspec-archive.md
    └── openspec-proposal.md
openspec/
├── AGENTS.md
├── changes/
│   └── archive/
├── project.md
└── specs/
AGENTS.md