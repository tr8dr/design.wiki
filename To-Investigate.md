In the context of splines, LS has:

1. BestFitFlexurePenalizer
   - this looks to have both curvature penalty as well as length penalty
2. LatentStateResponseModel
   - seems to be his spline calibration function
3. FunctionSetBuilder::HyperbolicTensionBasisSet
   - sets up basis and tension as arguments?
4. DiscountCurveRegressor::setupRegressors()
   - creates a test curve and calls to non-linear calibration (why test inside non-test obj?)
   - calls NonLinearBuild with the knots (I believe)
5. eventual call to MultiSegmentSequenceBuilder::CreateCalibratedStretchEstimator
   - appears to take the times and zeros? and applies smoothing, though yet to determine where / how
   - org.drip.spline.grid.Span appears to be a spline (with multiple segments), can see its use in: DiscountFactorDiscountCurve
6. Creation of spline on points:
   - MultiSegmentSequenceBuilder::CreateCalibratedStretchEstimator -> MultiSegmentSequence
   - calls CreateCalibratedStretchEstimator


