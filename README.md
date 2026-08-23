<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>口腔医学知识问答系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 28px;
            margin-bottom: 10px;
        }

        .header p {
            opacity: 0.9;
            font-size: 14px;
        }

        .chat-container {
            height: 500px;
            overflow-y: auto;
            padding: 20px;
            background: #f8f9fa;
        }

        .message {
            margin-bottom: 20px;
            display: flex;
            align-items: flex-start;
        }

        .message.user {
            justify-content: flex-end;
        }

        .message-content {
            max-width: 70%;
            padding: 12px 16px;
            border-radius: 18px;
            line-height: 1.6;
            word-wrap: break-word;
            font-size: 15px;
        }

        .message.user .message-content {
            background: #667eea;
            color: white;
            border-bottom-right-radius: 4px;
        }

        .message.assistant .message-content {
            background: white;
            color: #333;
            border: 1px solid #e0e0e0;
            border-bottom-left-radius: 4px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .message.loading .message-content {
            background: #f0f0f0;
            color: #999;
        }

        .input-container {
            display: flex;
            padding: 20px;
            background: white;
            border-top: 1px solid #e0e0e0;
        }

        #questionInput {
            flex: 1;
            padding: 12px 16px;
            border: 2px solid #e0e0e0;
            border-radius: 25px;
            font-size: 15px;
            outline: none;
            transition: border-color 0.3s;
        }

        #questionInput:focus {
            border-color: #667eea;
        }

        #sendButton {
            margin-left: 10px;
            padding: 12px 24px;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 15px;
            cursor: pointer;
            transition: background 0.3s;
        }

        #sendButton:hover {
            background: #5a67d8;
        }

        #sendButton:disabled {
            background: #ccc;
            cursor: not-allowed;
        }

        .info-bar {
            padding: 15px 20px;
            background: #f8f9fa;
            border-top: 1px solid #e0e0e0;
            font-size: 12px;
            color: #666;
            text-align: center;
        }

        .sources {
            margin-top: 8px;
            font-size: 12px;
            color: #888;
        }

        @media (max-width: 600px) {
            .message-content {
                max-width: 85%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🦷 口腔医学知识问答系统</h1>
            <p>基于RAG技术的智能问答助手</p>
        </div>
        
        <div class="chat-container" id="chatContainer">
            <div class="message assistant">
                <div class="message-content">
                    您好！我是口腔医学知识助手。您可以问我关于牙体组织结构、颌骨、三叉神经、面部肌肉、颞下颌关节等方面的问题。
                </div>
            </div>
        </div>
        
        <div class="input-container">
            <input type="text" id="questionInput" placeholder="请输入您的问题..." />
            <button id="sendButton" onclick="sendQuestion()">发送</button>
        </div>
        
        <div class="info-bar">
            <div>💡 提示：系统会检索相关知识并生成回答</div>
            <div class="sources" id="sourcesInfo"></div>
        </div>
    </div>

    <script>
        // 知识库数据（从之前的JSON数组复制过来）
        const knowledgeBase = [
            {
                "text": "牙体组织结构由牙釉质、牙本质、牙骨质和牙髓构成。牙釉质覆盖在牙冠表面，是人体最坚硬的组织，无机物含量高达96%-97%，主要由羟基磷灰石晶体构成。其基本结构单位为釉柱，釉柱从釉牙本质界向牙表面呈放射状排列。牙本质构成牙齿主体，硬度低于釉质但高于骨质，无机物约占70%。牙本质内有牙本质小管，小管内含成牙本质细胞突起和神经末梢，因此当釉质磨损或龋坏暴露牙本质时，外界刺激会引起酸痛。牙本质具有修复性，受到刺激时可形成修复性牙本质。牙骨质覆盖在牙根表面，结构类似骨组织，通过牙周膜纤维将牙齿固定于牙槽窝内。"
            },
            {
                "text": "牙髓是位于牙髓腔内的疏松结缔组织，包含血管、神经、淋巴管及成纤维细胞、成牙本质细胞等多种细胞。牙髓通过根尖孔与牙周组织相通，主要功能包括形成牙本质、营养牙体组织、感觉刺激和防御修复。牙髓内神经主要为三叉神经分支，对疼痛极为敏感，任何刺激传入均表现为疼痛。由于牙髓位于坚硬的牙本质壁内，炎症时渗出物不易引流，压力急剧升高，可压迫神经产生剧烈疼痛。牙髓炎症若未及时处理，可经根尖孔扩散至根尖周组织，引起根尖周炎。年轻恒牙牙髓腔宽大、血运丰富，修复能力较强。"
            },
            {
                "text": "上颌骨是面中部最大的骨骼，左右各一，参与构成眼眶底、鼻腔侧壁和口腔顶部。上颌骨体部内含上颌窦，为上颌骨内最大的含气空腔，窦底与上颌后牙根尖关系密切，尤其是第一磨牙和第二前磨牙根尖常突入窦底。拔除上颌后牙或行根尖手术时需注意避免穿通上颌窦。上颌骨的血供主要来自上颌动脉的分支，血运丰富，因此骨折后愈合快，抗感染能力强。上颌骨与邻骨通过骨缝连接，形成面中部复合体。上颌骨骨折常表现为面中部塌陷、咬合关系紊乱和眶周淤血等。上颌骨内神经分布来自三叉神经上颌支。"
            },
            {
                "text": "下颌骨是面部最大且唯一可活动的骨骼，呈马蹄形，分为水平的下颌体和垂直的下颌支。下颌体上缘为牙槽突，容纳下颌牙齿。下颌支上端有两个突起，前方为冠突，是颞肌附着处；后方为髁突，与颞骨关节窝构成颞下颌关节。下颌支内侧面有下颌孔，下牙槽神经血管由此进入下颌管。下颌骨血供主要来自下牙槽动脉，相对上颌骨血运较差，骨折愈合较慢。下颌骨骨折好发于髁突颈部、下颌角、颏孔区和正中联合等薄弱部位。下颌骨的生长发育受髁突软骨和咀嚼功能影响。下颌骨内神经分布来自下牙槽神经。"
            },
            {
                "text": "三叉神经为第五对脑神经，是口腔颌面部最主要的感觉神经和部分运动神经。三叉神经分为眼神经、上颌神经和下颌神经三大分支。眼神经经眶上裂入眶，分布于眼球、泪腺、结膜及额部皮肤等。上颌神经由圆孔出颅，主要分布于上颌牙齿、牙龈、上颌窦黏膜、鼻黏膜及下睑至口裂之间的面部皮肤。上颌神经的主要分支包括颧神经、翼腭神经和上牙槽神经。其中上牙槽神经分前、中、后三支，分布于上颌各牙及颊侧牙龈。上颌神经阻滞麻醉常在翼腭窝或眶下孔进行。"
            },
            {
                "text": "下颌神经为三叉神经最大分支，属混合神经，由卵圆孔出颅。其感觉纤维分布于下颌牙齿、牙龈、口底、舌前2/3黏膜及耳颞区和颏部皮肤。运动纤维支配咀嚼肌群，包括咬肌、颞肌、翼内肌和翼外肌。下颌神经主要分支有颊神经、舌神经、下牙槽神经和耳颞神经。下牙槽神经经下颌孔入下颌管，沿途分布于下颌各牙，末支出颏孔为颏神经，分布于颏部皮肤和下唇黏膜。舌神经在口底走行时与下颌下腺导管关系密切，口腔颌面手术中需注意鉴别和保护。三叉神经痛常见于第二、三支分布区域。"
            },
            {
                "text": "面部表情肌主要受面神经支配，分布在眼、鼻、口周围皮下，收缩时牵动皮肤产生各种表情。口周表情肌包括口轮匝肌、提上唇肌、降下唇肌、笑肌和颊肌等。口轮匝肌环绕口裂，收缩时闭口，是口腔前庭外侧壁的重要肌性结构。颊肌位于颊部深层，起于上下颌骨磨牙区牙槽突，纤维向前汇入口轮匝肌，构成口腔前庭的外侧壁，参与咀嚼时保持食物在牙列咬合面上。提上唇肌和降下唇肌分别上提和下牵上唇及下唇。笑肌牵拉口角向外，形成微笑表情。这些肌肉的协调运动对发音、咀嚼和面部表情至关重要。"
            },
            {
                "text": "咀嚼肌群包括咬肌、颞肌、翼内肌和翼外肌，主要受三叉神经下颌支的运动纤维支配，负责下颌运动。咬肌起于颧弓下缘，止于下颌角外面，收缩时上提下颌骨。颞肌起于颞窝，止于下颌冠突，前部纤维上提下颌，后部纤维后拉下颌。翼内肌位于下颌支内侧面，起于翼突窝，止于下颌角内面，与咬肌协同上提下颌。翼外肌有上下两头，上头起于蝶骨大翼，下头起于翼突外侧板，均止于髁突颈部及关节囊，单侧收缩使下颌向对侧移动，双侧收缩协助开口。咀嚼肌与颞下颌关节功能密切相关。"
            },
            {
                "text": "颞下颌关节是人体最复杂的关节之一，由下颌骨髁突、颞骨关节窝和关节结节、关节盘、关节囊及韧带构成。髁突呈椭圆形，内外径长，前后径短。关节窝位于颞骨鳞部下面，前界为关节结节，后方为鼓鳞裂。关节盘由致密纤维软骨构成，呈双凹形，分前带、中间带和后带，将关节腔分为上腔和下腔。上腔允许关节盘与髁突整体滑动，下腔主要为髁突转动。关节囊较松弛，外侧由颞下颌韧带加强。关节运动包括开闭口、前伸、后缩和侧方运动。开闭口运动中，髁突先转动后滑动。"
            },
            {
                "text": "颞下颌关节紊乱病是口腔颌面部常见疾病，主要表现为关节区疼痛、弹响和下颌运动异常。其病因复杂，包括咬合因素、精神心理因素、创伤和不良习惯如紧咬牙、夜磨牙等。关节盘前移位是常见的结构异常，可导致开口初期弹响，患者常伴张口受限。翼外肌痉挛可引起关节区疼痛和开口受限。治疗以保守治疗为主，包括物理治疗、咬合板、药物治疗及关节腔灌洗等。口腔临床操作中，长时间大张口可能加重关节负担，治疗前需评估患者关节状况。影像学检查如锥形束CT和磁共振对评估关节结构有重要价值。"
            }
        ];

        // 简单的文本检索函数
        function searchKnowledge(query) {
            const results = [];
            const queryTerms = query.toLowerCase().split(/[\s,，。？?！!]+/).filter(term => term.length > 0);
            
            for (const item of knowledgeBase) {
                const text = item.text.toLowerCase();
                let score = 0;
                
                // 计算匹配度
                for (const term of queryTerms) {
                    if (text.includes(term)) {
                        score += term.length; // 匹配的词越长，权重越高
                    }
                }
                
                // 额外关键词匹配
                const keywords = {
                    '牙': ['牙釉质', '牙本质', '牙骨质', '牙髓', '牙齿'],
                    '骨': ['颌骨', '上颌骨', '下颌骨', '牙槽骨'],
                    '神经': ['三叉神经', '上颌神经', '下颌神经', '牙槽神经', '舌神经'],
                    '肌肉': ['咬肌', '颞肌', '翼内肌', '翼外肌', '表情肌', '颊肌'],
                    '关节': ['颞下颌关节', '关节盘', '髁突', '关节窝']
                };
                
                for (const [key, relatedTerms] of Object.entries(keywords)) {
                    if (query.includes(key)) {
                        for (const term of relatedTerms) {
                            if (text.includes(term)) {
                                score += 5;
                            }
                        }
                    }
                }
                
                if (score > 0) {
                    results.push({ item, score });
                }
            }
            
            // 按分数排序
            results.sort((a, b) => b.score - a.score);
            return results.slice(0, 3); // 返回前3个最相关的结果
        }

        // 生成回答
        function generateAnswer(query, searchResults) {
            if (searchResults.length === 0) {
                return "抱歉，我未能在知识库中找到与您问题相关的信息。您可以尝试询问关于牙体组织结构、颌骨、三叉神经、面部肌肉或颞下颌关节的问题。";
            }
            
            // 组合最相关的内容
            const combinedText = searchResults.map(r => r.item.text).join('\n\n');
            
            // 根据查询类型生成更自然的回答
            if (query.includes('什么') || query.includes('什么是') || query.includes('定义')) {
                const firstResult = searchResults[0].item.text;
                const sentences = firstResult.split('。');
                if (sentences.length >= 2) {
                    return sentences[0] + '。' + sentences[1] + '。';
                }
                return firstResult;
            } else if (query.includes('如何') || query.includes('怎么') || query.includes('怎样')) {
                const relevantText = searchResults[0].item.text;
                return "根据相关知识：" + relevantText;
            } else if (query.includes('区别') || query.includes('不同')) {
                return "根据知识库检索结果：\n" + combinedText;
            } else if (query.includes('症状') || query.includes('表现') || query.includes('特点')) {
                const relevantText = searchResults[0].item.text;
                return "以下是相关表现和特点：\n" + relevantText;
            } else {
                // 默认返回最相关的内容
                return searchResults[0].item.text;
            }
        }

        // 发送问题
        function sendQuestion() {
            const input = document.getElementById('questionInput');
            const question = input.value.trim();
            
            if (!question) return;
            
            // 清空输入
            input.value = '';
            
            // 显示用户问题
            addMessage('user', question);
            
            // 显示加载中
            const loadingMessage = addMessage('assistant', '正在检索知识库...', true);
            
            // 模拟异步处理
            setTimeout(() => {
                // 检索知识库
                const searchResults = searchKnowledge(question);
                
                // 生成回答
                const answer = generateAnswer(question, searchResults);
                
                // 更新消息
                updateMessage(loadingMessage, answer);
                
                // 显示来源信息
                if (searchResults.length > 0) {
                    document.getElementById('sourcesInfo').textContent = 
                        `📚 检索到 ${searchResults.length} 个相关知识片段`;
                } else {
                    document.getElementById('sourcesInfo').textContent = '📚 未找到相关知识点';
                }
            }, 500);
        }

        // 添加消息到聊天界面
        function addMessage(type, content, isLoading = false) {
            const chatContainer = document.getElementById('chatContainer');
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${type}`;
            if (isLoading) {
                messageDiv.classList.add('loading');
            }
            
            const contentDiv = document.createElement('div');
            contentDiv.className = 'message-content';
            contentDiv.textContent = content;
            
            messageDiv.appendChild(contentDiv);
            chatContainer.appendChild(messageDiv);
            
            // 滚动到底部
            chatContainer.scrollTop = chatContainer.scrollHeight;
            
            return messageDiv;
        }

        // 更新消息内容
        function updateMessage(messageElement, content) {
            messageElement.classList.remove('loading');
            const contentDiv = messageElement.querySelector('.message-content');
            contentDiv.textContent = content;
            
            // 滚动到底部
            const chatContainer = document.getElementById('chatContainer');
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        // 监听回车键
        document.getElementById('questionInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendQuestion();
            }
        });
    </script>
</body>
</html>
