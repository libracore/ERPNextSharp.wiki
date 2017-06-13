# Preparation
Get the [[client initialised|Initialise client]] first

# Getting a list of records

	if (client != null)
	{
		List<ERPObject> paymnets = client.ListObjects(DocType.PaymentEntry);

		listPaymentEntries.Items.Clear();
		foreach (ERPObject o in paymnets)
		{
			listPaymentEntries.Items.Add(o.Name);
		}
	}

# Reading a record
	if (client != null)
	{
		ERPObject obj = client.GetObject(DocType.PaymentEntry, paymentName);
		PaymentEntry payment = new PaymentEntry(obj);

		txtPaymentPartyType.Text = payment.PartyType;
		numPaymentAmount.Value = Convert.ToDecimal(payment.PaidAmount);
		txtPaymentReference.Text = payment.ReferenceNo;
		datePaymentDate.Value = payment.ReferenceDate;
	}

# Creating a new record
Note: the following fields are mandatory:  
* Account Paid From, 
* Account Currency
* Account Paid To
* Account Currency
* Paid Amount 
* Exchange Rate
* Paid Amount 
* Received Amount 
* Exchange Rate
* Received Amount 