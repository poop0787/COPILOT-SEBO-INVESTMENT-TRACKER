<!DOCTYPE html>
<html>
<head>
    <title>Dynamic Investment Tracker (Finnhub)</title>
    <style>
        table {
            border-collapse: collapse;
            width: 60%;
            margin: 30px auto;
        }
        th, td {
            border: 1px solid #555;
            padding: 10px;
            text-align: center;
        }
        th {
            background-color: #eee;
        }
    </style>
</head>
<body>
    <h2 style="text-align:center;">Stock Investment Tracker (Finnhub)</h2>
    <table id="investments">
        <thead>
            <tr>
                <th>Stock Name</th>
                <th>Current Price</th>
                <th>Previous Close</th>
                <th>All Time High (52w)</th>
            </tr>
        </thead>
        <tbody>
            <tr><td colspan="4">Loading...</td></tr>
        </tbody>
    </table>

    <script>
        const FINNHUB_KEY = 'd2mt7ehr01qsk3opcti0d2mt7ehr01qsk3opctig';

        const stocks = [
            { name: "Roblox (RBLX)", symbol: "RBLX" },
            { name: "Nvidia (NVDA)", symbol: "NVDA" },
            { name: "Vanguard Technology ETF (VGT)", symbol: "VGT" },
            { name: "Nintendo (NTDOY)", symbol: "NTDOY" }
        ];

        async function fetchStockData(symbol) {
            const quoteUrl = `https://finnhub.io/api/v1/quote?symbol=${symbol}&token=${FINNHUB_KEY}`;
            const metricUrl = `https://finnhub.io/api/v1/stock/metric?symbol=${symbol}&metric=all&token=${FINNHUB_KEY}`;
            const profileUrl = `https://finnhub.io/api/v1/stock/profile2?symbol=${symbol}&token=${FINNHUB_KEY}`;

            try {
                const [quoteRes, metricRes, profileRes] = await Promise.all([
                    fetch(quoteUrl).then(r => r.json()),
                    fetch(metricUrl).then(r => r.json()),
                    fetch(profileUrl).then(r => r.json())
                ]);

                let currentPrice = quoteRes.c ? `$${quoteRes.c}` : "N/A";
                let prevClose = quoteRes.pc ? `$${quoteRes.pc}` : "N/A";

                // 52 Week High
                let high52w = "N/A";
                let currency = profileRes.currency || "";
                if (metricRes.metric && metricRes.metric['52WeekHigh']) {
                    high52w = `$${metricRes.metric['52WeekHigh']}` + (currency ? ` (${currency})` : "");
                }

                return {
                    currentPrice,
                    prevClose,
                    high52w
                };
            } catch (error) {
                return { currentPrice: "Error", prevClose: "Error", high52w: "Error" };
            }
        }

        async function updateTable() {
            const tbody = document.querySelector("#investments tbody");
            tbody.innerHTML = "<tr><td colspan='4'>Loading...</td></tr>";

            const rows = await Promise.all(stocks.map(async stock => {
                const data = await fetchStockData(stock.symbol);
                return `
                    <tr>
                        <td>${stock.name}</td>
                        <td>${data.currentPrice}</td>
                        <td>${data.prevClose}</td>
                        <td>${data.high52w}</td>
                    </tr>
                `;
            }));

            tbody.innerHTML = rows.join("");
        }
        updateTable();
    </script>
</body>
</html>
