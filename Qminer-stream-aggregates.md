###TRecBuffer
###TTimeSeriesTick
Exponential Moving Average
* TTimeSeriesTick.OnAddRec(const TRec& Rec); // extract time and value and update both states
* TTimeSeriesTick.OnTime(const uint64& TmMsec); // update just the time state
* TTimeSeriesTick.OnStep(); // not implemented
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
* TMerger.OnAddRec(const TRec& Rec); // extract time and value and update both states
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

void TMerger::OnAddRec(const TQm::TRec& Rec, const TInt& FieldMapIdx) {
	const int InterpIdx = FieldMapIdx; //StoreIdFldIdPrBuffIdxH.GetDat(StoreIdInFldIdPr);
	
	// get record time and value
	TTm Tm; Rec.GetFieldTm(FieldMapV[InterpIdx].TmFldId, Tm);
	const uint64 RecTm = TTm::GetMSecsFromTm(Tm);
	TRec JoinRec;
	// do single join and get the record
	if (FieldMapV[FieldMapIdx].InFldJoinSeq.GetJoinIdV().Len() > 0) {
		JoinRec = Rec.DoSingleJoin(GetBase(), FieldMapV[FieldMapIdx].InFldJoinSeq.GetJoinIdV());
	} else {
		JoinRec = Rec;
	}
	// extract the value
	const TFlt RecVal = JoinRec.GetFieldFlt(FieldMapV[FieldMapIdx].InFldId);

	QmAssertR(NextInterpTm == TUInt64::Mx || RecTm >= NextInterpTm, "Timestamp of the next record is lower then the current interpolation time!");

	AddToBuff(InterpIdx, RecTm, RecVal);

	// checks
	if (!CheckInitialized(InterpIdx, RecTm)) { return; }
	HandleEdgeCases(RecTm);

	// interpolate points
	while (CanInterpolate()) {
		// interpolate point
		TFltV ValV(NInFlds,0);
		for (int i = 0; i < NInFlds; i++) {
			ValV.Add(InterpV[i]->Interpolate(NextInterpTm));
		}

		// add the record to the output store
		AddRec(ValV, NextInterpTm, Rec);
		// update the next interpolation time
		UpdateNextInterpTm();
	}
}
```
###TResampler
```
void TResampler::OnAddRec(const TRec& Rec) {
	QmAssertR(Rec.GetStoreId() == InStore->GetStoreId(), "Wrong store calling OnAddRec in Resampler");
    // get record time
    const uint64 RecTmMSecs = Rec.GetFieldTmMSecs(TimeFieldId);

    // update interpolators
    for (int FieldN = 0; FieldN < InFieldIdV.Len(); FieldN++) {
        // get field value
        const double Val = Rec.GetFieldFlt(InFieldIdV[FieldN]);
        // update interpolator
        InterpolatorV[FieldN]->AddPoint(Val, RecTmMSecs);
    }

    // only do this first time when interpolation time not defined
	if (InterpPointMSecs == 0) {
		InterpPointMSecs = RecTmMSecs;
		RefreshInterpolators(RecTmMSecs);
	}

	// warning if Rec time > InterpPointMSecs, this is the first update and we cannot interpolate
	if (!UpdatedP && !CanInterpolate()) {
		if (InterpPointMSecs < RecTmMSecs) {
			InfoLog("Warning: resampler: start interpolation time is lower than the first record time, cannot interpolate. If future timestamps will keep increasing it might be possible that the resampler will be stuck and unable to interpolate.");
		}
	}
	UpdatedP = true;

    // insert new records while the interpolators allow us
	while (InterpPointMSecs <= RecTmMSecs && CanInterpolate()) {
		// we start existing record
		PJsonVal JsonVal = Rec.GetJson(GetBase(), true, false, false, false, false);
		// update timestamp
		TStr RecTmStr = TTm::GetTmFromMSecs(InterpPointMSecs).GetWebLogDateTimeStr(true, "T", true);
		JsonVal->AddToObj(InStore->GetFieldNm(TimeFieldId), RecTmStr);

		// update fields
		for (int FieldN = 0; FieldN < InFieldIdV.Len(); FieldN++) {
			const double FieldVal = InterpolatorV[FieldN]->Interpolate(InterpPointMSecs);
			EAssertR(!TFlt::IsNan(FieldVal), "TResampler: interpolated to a NaN value!");
			JsonVal->AddToObj(InStore->GetFieldNm(InFieldIdV[FieldN]), FieldVal);
		}

		//TODO use TRec instead of PJsonVal
		// add new record
		uint64 NewRecId = OutStore->AddRec(JsonVal);
		if (OutStore->IsJoinNm("source")) {
			OutStore->AddJoin(OutStore->GetJoinId("source"), NewRecId, Rec.GetRecId(), 1);
		}

		InterpPointMSecs += IntervalMSecs;
	}

	RefreshInterpolators(RecTmMSecs);
}
```
###TFtrExtAggr
###TOnlineHistogram
###TTDigest
###TChiSquare
###TSlottedHistogram
###TOnlineSlottedHistogram
###TVecDiff