<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>單彥綸 | 個人簡介與產學連結</title>
    <style>
        :root {
            --primary-color: #2d5a27; 
            --accent-color: #f39c12; /* 加入一點溫暖的金橙色代表產學活力 */
            --bg-color: #f0f4f0;
        }

        body {
            background-color: var(--bg-color);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            font-family: "Microsoft JhengHei", sans-serif;
        }

        .card {
            background: white;
            width: 350px;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            text-align: center;
        }

        .avatar {
            width: 80px;
            height: 80px;
            background: var(--primary-color);
            color: white;
            font-size: 30px;
            line-height: 80px;
            border-radius: 50%;
            margin: 0 auto 15px;
        }

        h1 { color: var(--primary-color); margin-bottom: 5px; }
        .school { color: #777; margin-bottom: 20px; font-size: 0.9rem; }

        .btn-link {
            display: block;
            background: var(--primary-color);
            color: white;
            padding: 12px;
            margin-top: 15px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn-link:hover { background: var(--accent-color); }
        
        .btn-industry {
            background: transparent;
            color: var(--primary-color);
            border: 2px solid var(--primary-color);
        }
        
        .btn-industry:hover {
            background: var(--primary-color);
            color: white;
        }
    </style>
</head>
<body>

    <div class="card">
        <div class="avatar">單</div>
        <h1>單彥綸</h1>
        <p class="school">國立屏東科技大學 (NPUST)</p>
        
        <p style="text-align: left; font-size: 0.9rem; line-height: 1.6; color: #555;">
            你好！我是單彥綸。目前致力於專業學習，並積極關注校內的產學資源，期許能將學作結合。
        </p>

        <a href="industry.html" class="btn-link">查看我的專業簡介</a>
        <a href="industry.html" class="btn-link btn-industry">屏科大產學合作中心</a>
    </div>

</body>
</html>
