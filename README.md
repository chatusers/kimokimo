<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MP4视频网站 (手机版)</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f0f0f0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh; /* 确保内容至少占满整个视口高度 */
        }
        .video-container {
            width: 95%; /* 在手机上使用更大的宽度，更充分地利用屏幕空间 */
            max-width: 800px; /* 仍然设置一个最大宽度，防止在大屏幕上过度拉伸 */
            background-color: #fff;
            padding: 15px; /* 稍微减小内边距 */
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            box-sizing: border-box; /* 让padding和border包含在width内 */
        }
        video {
            width: 100%; /* 视频宽度100%适应容器 */
            max-width: 100%; /* 确保视频不会超出其父容器 */
            height: auto; /* 高度自动，保持视频比例 */
            display: block; /* 移除视频下方可能存在的额外空间 */
        }

        /* 媒体查询，针对小屏幕设备（如手机）的进一步优化 */
        @media (max-width: 600px) {
            .video-container {
                width: 95%; /* 在更小的屏幕上，依然保持较高的宽度 */
                padding: 10px; /* 进一步减小内边距 */
            }
            h1 {
                font-size: 1.5em; /* 调整标题字体大小 */
                text-align: center;
                margin-bottom: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="video-container">
        <h1>我的精彩视频</h1> <!-- 可以添加一个标题 -->
        <video controls>
            <source src="http://bestperfect2.wordpress.com " type="video/mp4">
            抱歉，您的浏览器不支持此视频格式。
        </video>
    </div>
</body>
</html>
