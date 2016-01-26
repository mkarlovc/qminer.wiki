###TRecBuffer
###TTimeSeriesTick
Exponential Moving Average
* TEma.OnAddRec(const TRec& Rec);
* TEma.OnTime(const uint64& TmMsec);
* TEma.OnStep();
```
// Time series tick.
void TTimeSeriesTick::OnAddRec(const TRec& Rec) {
	TickVal = ValReader.GetFlt(Rec);
	TmMSecs = Rec.GetFieldTmMSecs(TimeFieldId);
    InitP = true;
}

void TTimeSeriesTick::OnTime(const uint64& Time) {
	printf("Set Tick %i \n", Time);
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
###TResampler
###TFtrExtAggr
###TOnlineHistogram
###TTDigest
###TChiSquare
###TSlottedHistogram
###TOnlineSlottedHistogram
###TVecDiff