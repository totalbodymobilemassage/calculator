# calculator
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive Calculator</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  <style>
    /* Paste the optimized CSS from previous message here */
  </style>
</head>
<body>
  <div class="calculator-container">
    <div class="calculator-header">
      <h1>Property Pricing Calculator</h1>
      <p>Estimate Your Monthly Or Annual Cost Based On Your Property's Size</p>
    </div>

    <div class="calculator-body">
      <div class="input-group">
        <label for="residents">Number Of Current Residents</label>
        <div class="select-container">
          <select id="residents">
            <option value="0-100">0 - 100</option>
            <option value="101-250">101 - 250</option>
            <option value="251-500">251 - 500</option>
            <option value="501-1000">501 - 1000</option>
            <option value="1000+">1000+</option>
          </select>
        </div>
      </div>

      <div class="input-group">
        <label for="staff">Number Of Administrative Staff</label>
        <div class="select-container">
          <select id="staff">
            <option value="0-10">0 - 10</option>
            <option value="11-25">11 - 25</option>
            <option value="26-50">26 - 50</option>
            <option value="51-100">51 - 100</option>
            <option value="100+">100+</option>
          </select>
        </div>
      </div>

      <div class="input-group">
        <label for="units">Number Of Units <span class="highlight">*</span></label>
        <input type="number" id="units" class="units-input" placeholder="Enter Number Of Units" min="0">
      </div>

      <div class="billing-toggle">
        <div class="toggle-option active" data-period="monthly">Monthly Billing</div>
        <div class="toggle-option" data-period="annual">Annual Billing</div>
      </div>

      <div class="result-container">
        <div class="result-label">Your Estimated Price</div>
        <div class="result-price" id="price-result">$0</div>
        <div class="result-note" id="price-note">Based On Your Selections</div>
      </div>
    </div>

    <div class="calculator-footer">
      <p>All Prices Are In USD. * Final Price Determined Based On Your Selections.</p>
    </div>
  </div>

  <script>
    // Optional: Add interactivity here for price calculation
  </script>
</body>
</html>
