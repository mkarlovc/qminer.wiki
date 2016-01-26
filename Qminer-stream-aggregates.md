###TRecBuffer
###TTimeSeriesTick
Exponential Moving Average
* TEma.OnAddRec(const TRec& Rec); // extract time and value and update both states
* TEma.OnTime(const uint64& TmMsec); // update just the time state
* TEma.OnStep(); // not implemented
```
// Time series tick.
void TTimeSeriesTick::OnAddRec(const TRec& Rec) {
	TickVal = ValReader.GetFlt(Rec);
	TmMSecs = Rec.GetFieldTmMSecs(TimeFieldId);
    InitP = true;
}

void TTimeSeriesTick::OnTime(const uint64& Time) {
	TmMSecs = Time;
	InitP = true;
}
```
###TWinBuf
###TWinBufFlt
###TWinBufFtrSpVec
###TWinAggr
###TWinAggrSpVec
###TEma
Exponential Moving Average
* TEma.OnAddRec(const TRec& Rec);
* TEma.OnTime(const uint64& TmMsec);
* TEma.OnStep();

###TEmaSpVec
###TCov
###TCorr
###TMerger
```
void TMerger::OnAddRec(const TQm::TRec& Rec) {
	// extract all the input fields that belong to this store
	const TWPt<TStore> Store = Rec.GetStore();
	const uint& StoreId = Store->GetStoreId();

	const TIntSet& FieldMapIdxSet = StoreIdFldIdVH.GetDat(StoreId);

	// iterate through the input fields and call the other OnAddRecMethod
	int KeyId = FieldMapIdxSet.FFirstKeyId();
	while (FieldMapIdxSet.FNextKeyId(KeyId)) {
		const TInt& FieldMapIdx = FieldMapIdxSet.GetKey(KeyId);
		OnAddRec(Rec, FieldMapIdx);
	}
}
```
###TResampler
###TFtrExtAggr
###TOnlineHistogram
###TTDigest
###TChiSquare
###TSlottedHistogram
###TOnlineSlottedHistogram
###TVecDiff