<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Saroloan - Loan Repayment</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f5f5f5; margin: 0; padding: 10px; }
    .container { max-width: 650px; margin: 15px auto; background: white; border-radius: 16px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); overflow: hidden; }
    .header { background: #1a73e8; color: white; padding: 18px; text-align: center; font-size: 20px; font-weight: bold; }
    .section { padding: 20px; border-bottom: 1px solid #eee; }
    .step { background: #1a73e8; color: white; padding: 12px 20px; font-weight: bold; }
    .detail { display: flex; justify-content: space-between; align-items: center; padding: 12px 0; border-bottom: 1px solid #f0f0f0; }
    .copy-btn { background: #1a73e8; color: white; border: none; padding: 8px 16px; border-radius: 6px; cursor: pointer; font-size: 14px; }
    .amount { font-size: 36px; font-weight: bold; color: #d32f2f; text-align: center; margin: 15px 0; }
    .warning { background: #fff3cd; padding: 12px; border-radius: 8px; margin: 15px 0; font-size: 14px; }
    input { width: 100%; padding: 14px; font-size: 16px; border: 1px solid #ddd; border-radius: 8px; margin: 10px 0; }
    button.submit { background: #1a73e8; color: white; width: 100%; padding: 16px; font-size: 18px; border: none; border-radius: 8px; margin-top: 10px; }
    .success { color: green; text-align: center; display: none; }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">Saroloan - Loan Repayment</div>

    <div class="section">
      <div class="step">Step 1 : Copy Payment Details</div>
      
      <div class="detail">
        <div><strong>Merchant / App</strong><br>Saroloan</div>
        <button class="copy-btn" onclick="copyText('Saroloan')">Copy</button>
      </div>
      
      <div class="detail">
        <div><strong>Amount</strong><br><span id="amountDisplay" style="font-size:24px;color:#d32f2f;">₹2515</span></div>
        <button class="copy-btn" onclick="copyAmount()">Copy</button>
      </div>
      
      <div class="detail">
        <div><strong>UPI ID</strong><br><span id="upiDisplay">mohdba61198@nyes</span></div>
        <button class="copy-btn" onclick="copyUPI()">Copy</button>
      </div>
      
      <p style="color:green; margin:10px 0;">✅ Secure Payment &nbsp; ✅ Verified Merchant</p>
    </div>

    <div class="section">
      <div class="step">Step 2 : Complete Payment Using Any UPI App</div>
      <div class="warning">
        ⚠️ Do not use old payment details. Always complete payment immediately.
      </div>
      
      <button onclick="openUPI()" style="background:#34a853; color:white; width:100%; padding:16px; border:none; border-radius:8px; font-size:17px; margin:10px 0;">
        Open UPI Apps (PhonePe / GPay / Paytm)
      </button>
      
      <div style="text-align:center; margin:15px 0;">
        <small>Or scan QR code below</small>
        <div id="qrcode" style="margin:15px auto; display:inline-block;"></div>
      </div>
    </div>

    <div class="section">
      <div class="step">Step 3 : Enter UTR / Reference Number</div>
      <input type="text" id="utr" placeholder="Enter 12 digit UTR Number" maxlength="12">
      <button class="submit" onclick="submitUTR()">Submit UTR</button>
      <div id="successMsg" class="success">✅ Payment Confirmed! Thank you.</div>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/qrcode.js@1.0.0/qrcode.min.js"></script>
  <script>
    function getParams() {
      const params = new URLSearchParams(window.location.search);
      return {
        amount: params.get('amount') || '2515',
        upi: params.get('upi') || 'mohdba61198@nyes',
        note: params.get('note') || 'Loan Repayment'
      };
    }

    window.onload = function() {
      const p = getParams();
      document.getElementById('amountDisplay').textContent = '₹' + p.amount;
      document.getElementById('upiDisplay').textContent = p.upi;

      const qrUrl = `upi://pay?pa=\( {encodeURIComponent(p.upi)}&pn=Saroloan&am= \){p.amount}&tn=${encodeURIComponent(p.note)}&cu=INR`;
      
      new QRCode(document.getElementById("qrcode"), {
        text: qrUrl,
        width: 220,
        height: 220
      });
    };

    function copyText(text) {
      navigator.clipboard.writeText(text);
      alert("Copied: " + text);
    }

    function copyAmount() {
      const amount = document.getElementById('amountDisplay').textContent;
      navigator.clipboard.writeText(amount);
      alert("Amount copied!");
    }

    function copyUPI() {
      const upi = document.getElementById('upiDisplay').textContent;
      navigator.clipboard.writeText(upi);
      alert("UPI ID copied!");
    }

    function openUPI() {
      const p = getParams();
      const upiUrl = `upi://pay?pa=\( {encodeURIComponent(p.upi)}&pn=Saroloan&am= \){p.amount}&tn=Loan%20Repayment&cu=INR`;
      window.location.href = upiUrl;
    }

    function submitUTR() {
      const utr = document.getElementById('utr').value.trim();
      if (utr.length === 12) {
        document.getElementById('successMsg').style.display = 'block';
        alert("✅ UTR Submitted Successfully! Your payment will be verified soon.");
      } else {
        alert("Please enter valid 12 digit UTR number");
      }
    }
  </script>
</body>
</html>
