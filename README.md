<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>이지메이커 교육 커리큘럼</title>
    <style>
        :root {
            --bg-color: #e8f5e9;
            --card-bg: #ffffff;
            --text-color: #2c3e50;
            --accent-color: #34495e;
        }

        body {
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
            background-color: var(--bg-color);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            color: var(--accent-color);
            font-size: 2.5rem;
            margin-bottom: 5px;
            font-weight: 900;
            letter-spacing: -1px;
        }

        .header p {
            background-color: #3498db;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            display: inline-block;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .grid-container {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            width: 100%;
            max-width: 500px;
        }

        .card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 20px;
            text-align: center;
            text-decoration: none;
            color: var(--text-color);
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            transition: transform 0.2s, box-shadow 0.2s;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            aspect-ratio: 1 / 1;
        }

        .card:active {
            transform: scale(0.95);
            background-color: #f8f9fa;
        }

        .card-title {
            font-size: 1.1rem;
            font-weight: bold;
            margin-bottom: 10px;
            color: #4a6fa5;
        }

        .icon-placeholder {
            width: 60px;
            height: 60px;
            background-color: #f0f2f5;
            border-radius: 50%;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        @media (max-width: 360px) {
            .grid-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>EZMAKER</h1>
        <p>[ 이지메이커 교육 커리큘럼 ]</p>
    </div>

    <div class="grid-container">
        <a href="https://drive.google.com/file/d/1aIOAbYc5BHTOOBDDJ8d7mjMtmH-C9TZu/view" class="card" target="_blank">
            <div class="card-title">풍력발전장치 ></div>
            <div class="icon-placeholder">🌬️</div>
        </a>

        <a href="https://drive.google.com/file/d/1BPJzDAe5l6L3PJaq7PTnXXRfJlM-nt3s/view?usp=sharing" class="card" target="_blank">
            <div class="card-title">스마트하우스 ></div>
            <div class="icon-placeholder">🏠</div>
        </a>

        <a href="https://drive.google.com/file/d/1smneOp05MbXiF3MweZZtoYO0F42mLGJU/view?usp=sharing" class="card" target="_blank">
            <div class="card-title">지진감지시스템 ></div>
            <div class="icon-placeholder">📉</div>
        </a>

        <a href="https://drive.google.com/file/d/14Wgkpj3ZIso8iqlNMpk6MwOl4Q_ARFCU/view?usp=sharing" class="card" target="_blank">
            <div class="card-title">스마트화분 ></div>
            <div class="icon-placeholder">🪴</div>
        </a>

        <a href="https://drive.google.com/file/d/1kmNgj8SAr_knSMBMwxoEp0POtUvuhE5s/view?usp=sharing" class="card" target="_blank">
            <div class="card-title">공기압센서 ></div>
            <div class="icon-placeholder">🚀</div>
        </a>

        <a href="https://drive.google.com/file/d/1Tyu1LZCwdsTI-jebSoA47TADeEENXPKs/view?usp=sharing" class="card" target="_blank">
            <div class="card-title">수중온도센서 ></div>
            <div class="icon-placeholder">🌡️</div>
        </a>
    </div>

</body>
</html>
