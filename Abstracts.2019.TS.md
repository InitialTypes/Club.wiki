# Team semantics for dependence logic

*by TBD*

## Abstract

*TBD*

## Notes

* The partially ordered/branching/Henkin quantifier

  <math>
    <mrow>
      <mrow>
        <mo>(</mo>
        <mfrac linethickness="0">
          <mrow>
            <mrow><mo>∀</mo><mi>x</mi></mrow>
            <mrow><mo>∃</mo><mi>y</mi></mrow>
          </mrow>
          <mrow>
            <mrow><mo>∀</mo><mi>u</mi></mrow>
            <mrow><mo>∃</mo><mi>v</mi></mrow>
          </mrow>
        </mfrac>
        <mo>)</mo>
      </mrow>
      <mrow>
        <mi>φ</mi>
        <mrow>
          <mo>(</mo>
          <mi>x</mi>
          <mo>,</mo>
          <mi>y</mi>
          <mo>,</mo>
          <mi>u</mi>
          <mo>,</mo>
          <mi>v</mi>
          <mo>,</mo>
          <mover accent="true"><mi>z</mi><mo>‾</mo></mover>
          <mo>)</mo>
        </mrow>
      </mrow>
      <mo>⟺</mo>
      <mrow>
        <mrow>
          <mrow><mo>∃</mo><mi>f</mi></mrow>
          <mrow><mo>∃</mo><mi>g</mi></mrow>
          <mrow><mo>∀</mo><mi>x</mi></mrow>
          <mrow><mo>∀</mo><mi>u</mi></mrow>
        </mrow>
        <mrow>
          <mi>φ</mi>
          <mrow>
            <mo>(</mo>
            <mi>x</mi>
            <mo>,</mo>
            <mrow>
              <mi>f</mi>
              <mrow>
                <mo>(</mo>
                <mi>x</mi>
                <mo>)</mo>
              </mrow>
            </mrow>
            <mo>,</mo>
            <mi>u</mi>
            <mo>,</mo>
            <mrow>
              <mi>g</mi>
              <mrow>
                <mo>(</mo>
                <mi>u</mi>
                <mo>)</mo>
              </mrow>
            </mrow>
            <mo>,</mo>
            <mover accent="true"><mi>z</mi><mo>‾</mo></mover>
            <mo>)</mo>
          </mrow>
        </mrow>
      </mrow>
    </mrow>
  </math>

  can be expressed using a dependence atom as

  <math>
    <mrow>
      <mrow>
        <mo>(</mo>
        <mfrac linethickness="0">
          <mrow>
            <mrow><mo>∀</mo><mi>x</mi></mrow>
            <mrow><mo>∃</mo><mi>y</mi></mrow>
          </mrow>
          <mrow>
            <mrow><mo>∀</mo><mi>u</mi></mrow>
            <mrow><mo>∃</mo><mi>v</mi></mrow>
          </mrow>
        </mfrac>
        <mo>)</mo>
      </mrow>
      <mrow>
        <mi>φ</mi>
        <mrow>
          <mo>(</mo>
          <mi>x</mi>
          <mo>,</mo>
          <mi>y</mi>
          <mo>,</mo>
          <mi>u</mi>
          <mo>,</mo>
          <mi>v</mi>
          <mo>,</mo>
          <mover accent="true"><mi>z</mi><mo>‾</mo></mover>
          <mo>)</mo>
        </mrow>
      </mrow>
      <mo>⟺</mo>
      <mrow>
        <mrow><mo>∀</mo><mi>x</mi></mrow>
        <mrow><mo>∃</mo><mi>y</mi></mrow>
        <mrow><mo>∀</mo><mi>u</mi></mrow>
        <mrow><mo>∃</mo><mi>v</mi></mrow>
      </mrow>
      <mrow>
        <mo>(</mo>
        <mrow>
          <mrow>
            <mi>=</mi>
            <mrow>
              <mo>(</mo>
              <mover accent="true"><mi>z</mi><mo>‾</mo></mover>
              <mo>,</mo>
              <mi>u</mi>
              <mo>,</mo>
              <mi>v</mi>
              <mo>)</mo>
            </mrow>
          </mrow>
          <mo>∧</mo>
          <mrow>
            <mi>φ</mi>
            <mrow>
              <mo>(</mo>
              <mi>x</mi>
              <mo>,</mo>
              <mrow>
                <mi>f</mi>
                <mrow>
                  <mo>(</mo>
                  <mi>x</mi>
                  <mo>)</mo>
                </mrow>
              </mrow>
              <mo>,</mo>
              <mi>u</mi>
              <mo>,</mo>
              <mrow>
                <mi>g</mi>
                <mrow>
                  <mo>(</mo>
                  <mi>u</mi>
                  <mo>)</mo>
                </mrow>
              </mrow>
              <mo>,</mo>
              <mover accent="true"><mi>z</mi><mo>‾</mo></mover>
              <mo>)</mo>
            </mrow>
          </mrow>
        </mrow>
        <mo>)</mo>
     </mrow>
    </mrow>
  </math>
* Dependence logic has the same expressive power as existential second order logic.

## References

1. Jouko Väänänen. 2007. Dependence Logic &mdash; A New Approach to Independence Friendly Logic.
2. Leon Henkin. 1961. Some Remarks on Infinitely Long Formulas.
3. Juha Kontinen and Jouko Väänänen. 2009. On Definability in Dependence Logic.
