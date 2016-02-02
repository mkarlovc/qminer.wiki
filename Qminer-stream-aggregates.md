###TTimeSeriesTick
* Constructor requires interpolator type. Default and for now only interpolator is "prevPoint"
* TTimeSeriesTick.OnAddRec(const TRec& Rec); // extract time and value and update both states
* TTimeSeriesTick.OnTime(const uint64& TmMsec); // update just the time state, interpolate value
* TTimeSeriesTick.OnStep(); // not implemented
```
// Time series tick.
void TTimeSeriesTick::OnAddRec(const TRec& Rec) {
	TickVal = ValReader.GetFlt(Rec);
	TmMSecs = Rec.GetFieldTmMSecs(TimeFieldId);
	InitP = true; // should be decided by interpolator
}

void TTimeSeriesTick::OnTime(const uint64& Time) {
	TmMSecs = Time;
	// previous point interpolator does do nothing
}
```
Node example:
```
store.push({ Time: '2015-06-10T14:13:35.400', Value: 9 });
store.push({ Time: '2015-06-10T14:13:32.0', Value: 10 });
var date = new Date();
var current = date.getTime();
tick.onTime(current);
console.log("out date:");
var outdate = new Date(tick.getTimestamp() - 11644473600000);
console.log(outdate.toString());
```
###TWinBuf - x (add exception)
* TWinBuf.onAdd(TRec) // extracts time and value, moves the window
* TWinBuf.onTime(TTm) // just moves the window
* TWinBuf.onTick() // no implementation
```
template <class TVal>
void TWinBuf<TVal>::OnAddRec(const TRec& Rec) {
	InitP = true;

	Timestamp = Rec.GetFieldTmMSecs(TimeFieldId);

	A = B;
	// B = first record ID in the buffer, or first record ID after the buffer (indicates an empty buffer)
	while (BeforeBuffer(B, Timestamp)) {
		B++;
	}

	C = D;
	// D = the first record ID after the buffer
	while (!AfterBuffer(D, Timestamp)) {
		D++;
	}

	// Call update on all incomming records, which includes records that skipped the buffer (both incomming and outgoing at the same time)
	// C + Skip, D - 1
	for (uint64 RecId = C; RecId < D; RecId++) {
		RecUpdate(RecId);
	}
	//Print(true);
}
```
###TEma - x
Exponential Moving Average
* TEma.OnAddRec(const TRec& Rec); // calls OnStep();
* TEma.OnTime(const uint64& TmMsec); // calls OnStep();
* TEma.OnStep(); // takes time and value from the input aggregate (uses the current TEma.onAdd() code)
```
void TEma::OnStep() {
	if (InAggr->IsInit()) {
		Ema.Update(InAggrVal->GetFlt(), InAggrVal->GetTmMSecs());
	}
}

void TEma::Update(const double& Val, const uint64& NewTmMSecs) {
	double TmInterval1;
	// EMA(first_point) = first_point (no smoothing is possible)
	if (InitMinMSecs == 0) {
		if (LastVal == TFlt::Mn) { LastVal = Val; Ema = Val; TmMSecs = NewTmMSecs; InitP = true;  return; }
	}
	if(NewTmMSecs == TmMSecs) {
		TmInterval1 = 1.0;
    } else{
		TmInterval1 = (double)(NewTmMSecs - TmMSecs);
    }
	if (InitP) {
		// computer parameters for EMA
		double Alpha;
		if (Decay == 0.0) {			
			Alpha = TmInterval1 / TmInterval;
		} else {			
			Alpha = TmInterval1 / TmInterval  * (-1.0) * TMath::Log(Decay);
		}
		const double Mi = exp(-Alpha);
		const double Ni = GetNi(Alpha, Mi);
		// compute new ema
		Ema = Mi*Ema + (Ni - Mi)*LastVal + (1.0 - Ni)*Val;
	} else {
		// update buffers
		InitValV.Add(Val);
		InitMSecsV.Add(NewTmMSecs);
		// initialize when enough data
		const uint64 StartInitMSecs = InitMSecsV[0] + InitMinMSecs;
		if (StartInitMSecs < NewTmMSecs) {
			// Initialize using "buildup time interval",
			//TODO: check how interpolation type influences this code
			const int Vals = InitMSecsV.Len();	
			// compute weights for each value in buffer
			TFltV WeightV(Vals, 0);
			for (int ValN = 0; ValN < Vals; ValN++) {
				const double Alpha = (double)(TmInterval1) / Decay;
				WeightV.Add(exp(-Alpha));
			}
			// normalize weights so they sum to 1.0
			TLinAlg::NormalizeL1(WeightV);
			// compute initial value of EMA as weighted sum
			Ema = TLinAlg::DotProduct(WeightV, InitValV);
			// mark that we are done and clean up after us
			InitP = true; InitValV.Clr(); InitMSecsV.Clr();
		}
	}
	// update last value
	LastVal = Val;
	// update curret time
	TmMSecs = NewTmMSecs;
}
```
###TRecBuffer - x add exceptions
* TRecBuffer.OnAddRec(const TRec& Rec);
* TRecBuffer.OnTime(const uint64& TmMsec); // do nothing
* TRecBuffer.OnStep(); // do nothing
```
void TRecBuffer::OnAddRec(const TRec& Rec) {
	QmAssertR(Rec.IsByRef(), "TRecBuffer::OnAddRec supports records by ref only!"); 
	QmAssertR(Rec.GetStoreId() == Store->GetStoreId(), "TRecBuffer::OnAddRec record store id mismatch"); 
	Buffer.Update(Rec.GetRecId());
}
```
###TWinAggr
* TWinAggr.OnAddRec(const TRec& Rec); // call OnStep
* TWinAggr.OnTime(const uint64& TmMsec); // call OnStep
* TWinAggr.OnStep(); // same as now OnAddRec

###TCov - x
* TCov.OnAddRec(const TRec& Rec);  // call OnStep
* TCov.OnTime(const uint64& TmMsec);  // call OnStep
* TCov.OnStep();  // same as now OnAddRec
```
void TCov::OnAddRec(const TRec& Rec) {
    TFltV ValVX; InAggrValX->GetOutValV(ValVX);
    TUInt64V TmMSecsV; InAggrValX->GetOutTmMSecsV(TmMSecsV);        
    TFltV ValVY; InAggrValY->GetOutValV(ValVY);
	if (InAggrX->IsInit() && InAggrY->IsInit()) {
		Cov.Update(InAggrValX->GetInVal(), InAggrValY->GetInVal(), 
            InAggrValX->GetInTmMSecs(), ValVX, ValVY, TmMSecsV, InAggrValX->GetVals());
	}
}
```
###TCorr - x
* TCorr.OnAddRec(const TRec& Rec);  // call OnStep
* TCorr.OnTime(const uint64& TmMsec);  // call OnStep
* TCorr.OnStep(); // same as now OnAddRec

###TMerger - x
* TMerger.OnAddRec(const TRec& Rec);
* .OnTime(const uint64& TmMsec); // exception: not supported
* .OnStep(); // throw exception: should not be executed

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
###TResampler - x
* TResampler.OnAddRec(const TRec& Rec); // same as now
* TResampler.OnTime(const uint64& TmMsec); // exception: not supported
* TResampler.OnStep(); // expection: should not be executed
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
TFtrExtAggr.OnAddRec(const TRec& Rec); // same as now
TFtrExtAggr.OnTime(...); // do nothing
TFtrExtAggr.OnStep(); // do nothing
```
void TFtrExtAggr::OnAddRec(const TRec& Rec) {
	FtrSpace->GetFullV(Rec, Vec);
}
```
###TOnlineHistogram
* .OnAddRec(const TRec& Rec); // call OnStep
* .OnTime(const uint64& TmMsec); // call OnStep
* .OnStep(); // same as OnAddRec now
```
void TOnlineHistogram::OnAddRec(const TRec& Rec) {
	if (BufferedP) {
		TFltV UpdateV;
		InAggrValBuffer->GetInValV(UpdateV);
		for (int ElN = 0; ElN < UpdateV.Len(); ElN++) {
			Model.Increment(UpdateV[ElN]);
		}
		TFltV ForgetV;
		InAggrValBuffer->GetOutValV(ForgetV);
		for (int ElN = 0; ElN < ForgetV.Len(); ElN++) {
			Model.Decrement(ForgetV[ElN]);
		}
	} else {
		Model.Increment(InAggrVal->GetFlt());
	}
}


```
###TTDigest
* TTDigest.OnAddRec(const TRec& Rec) // currently doesn't use timestamp
* .OnAddRec(const TRec& Rec); // call OnStep
* .OnTime(const uint64& TmMsec); // call OnStep
* .OnStep(); // same as OnAddRec now
```
void TTDigest::OnAddRec(const TRec& Rec) {
    TFlt Val = InAggrVal->GetFlt();
	if (InAggr->IsInit()) {
	    Model.Update(Val);
	}
}

void TTDigest::Update(const double& V, const double& Count) {
	if (TempLast >= TempWeight.Len()) {
		MergeValues();
	}
	TInt N_ = TempLast++;
	TempWeight[N_] = Count;
	TempMean[N_] = V;
	UnmergedSum += Count;
	MergeValues();
}
```
###TChiSquare
* .OnAddRec(const TRec& Rec); // call OnStep
* .OnTime(const uint64& TmMsec); // call OnStep
* .OnStep(); // same as OnAddRec now
```
void TChiSquare::OnAddRec(const TRec& Rec) {
    TFltV ValVX; InAggrValX->GetValV(ValVX);        
    TFltV ValVY; InAggrValY->GetValV(ValVY);
	if (InAggrX->IsInit() && InAggrY->IsInit()) {
		ChiSquare.Update(ValVX, ValVY);
	}
}
void TChiSquare::Update(const TFltV& OutValVX, const TFltV& OutValVY) {
	Chi2 = 0.0;	
	EAssertR(OutValVX.Len() == OutValVY.Len(), "TChiSquare: histogram dimensions do not match!");
	// http://www.itl.nist.gov/div898/software/dataplot/refman1/auxillar/chi2samp.htm
	double SumR = TLinAlg::SumVec(OutValVX);
	double SumS = TLinAlg::SumVec(OutValVY);
	// Do nothing if zero histogram is detected
	if (SumR <= 0.0 || SumS <= 0.0) { return; }
	double K1 = TMath::Sqrt(SumS / SumR);
	double K2 = 1.0 / K1;
	for (int ValN = 0; ValN < OutValVX.Len(); ValN++) {
		double Ri = OutValVX[ValN];
		double Si = OutValVY[ValN];
		double RpS = Ri + Si;
		if (RpS > 0) {
			Chi2 += TMath::Sqr(K1 * Ri - K2 * Si) / RpS;
		}
	}
	if (Chi2 == 0.0) {
		P = TFlt::PInf;
	}
	else {
		P = TSpecFunc::GammaQ(0.5*(DegreesOfFreedom), 0.5*(Chi2));
	}
}
```
###TOnlineSlottedHistogram
* .OnAddRec(const TRec& Rec); // call OnStep
* .OnTime(const uint64& TmMsec); // call OnStep
* .OnStep(); // same as OnAddRec now
```
void TOnlineSlottedHistogram::OnAddRec(const TRec& Rec) {
	if (BufferedP) {
		LastTm = InAggrValBuffer->GetInTmMSecs();
		Model->Add(InAggrValBuffer->GetInTmMSecs(), (int)InAggrValBuffer->GetInVal());
		TFltV ForgetV;
		TUInt64V ForgetTmV;
		InAggrValBuffer->GetOutValV(ForgetV);
		InAggrValBuffer->GetOutTmMSecsV(ForgetTmV);
		for (int ElN = 0; ElN < ForgetV.Len(); ElN++) {
			Model->Remove(ForgetTmV[ElN], (int)ForgetV[ElN]);
		}
	} else {
		LastTm = InAggrVal->GetTmMSecs();
		Model->Add(InAggrVal->GetTmMSecs(), (int)InAggrVal->GetFlt());
	}
}
```
###TVecDiff
* .OnAddRec(const TRec& Rec); // call OnStep
* .OnTime(const uint64& TmMsec); // call OnStep
* .OnStep(); // do nothing /_(o.o)_/