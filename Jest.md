# Promise 

### Resolve promise inside a function

This is the function test:
```
const openMap = (lat: string, lng: string): void => {
        const url = 'dummy';

        Linking.canOpenURL(url || '').then(supported => {
            if (supported) {
                Linking.openURL(url || '');
            } else {
                const browserUrl = `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`;
                Linking.openURL(browserUrl);
            }
        });
    }
```


You can see that the function we want to test do not return a Promise so we can't use async/await on this function to wait for promise resolution.

The solution is:

```
const flushPromises = () => new Promise(setImmediate);

test('Test openMap function. ', async () => {
        const spy1 = jest.spyOn(Linking, 'canOpenURL').mockResolvedValue(true);
        const spy2 = jest.spyOn(Linking, 'openURL').mockImplementation(() => Promise.resolve());
        const spy3 = jest.spyOn(Platform, 'select').mockResolvedValue(true);
	ReactNativeNavigation.openMap('15', '20');
	await flushPromises();
        expect(spy1).toHaveBeenCalled();
        expect(spy2).toHaveBeenCalled();
        expect(spy3).toHaveBeenCalled();
    });
```
flushPromises will kick off all the pending promises, including the one inside the function openUrl ===> it does the trick

or use for jest 27+
```
await new Promise(process.nextTick);
```
### Delayed a promise response in mock
```
jest.spyOn(deviceUpgradeApiService, 'getAccessoriesList').mockImplementation(() => new Promise((resolve) => setTimeout(() => resolve([null, {} as AccessoriesPayload]), 20000)));
```

# Hooks

### useSelector

```
import { useSelector } from 'react-redux';

export const mockedUseSelector = <T>(mockedState: T) => (callback: (arg: T) => void): void => callback(mockedState);

jest.mock('react-redux', () => ({
  ...jest.requireActual<any>('react-redux'),
  useSelector: jest.fn()
}));

describe(`my suite`, ()=>{
   beforeEach(() => {
    (useSelector as jest.Mock).mockImplementation(() => ({ key: "value" }));
  });

  afterEach(() => (useSelector as jest.Mock).mockClear());

  test.....
})
```
Or better option:
```
jest.mock('react-redux', () => ({
  ...jest.requireActual<any>('react-redux'),
  useSelector: jest.fn(),
}));
export const mockedUseSelector = <T>(mockedState: T) => (callback: (arg: T) => void): void => callback(mockedState);
beforeAll(() => {
     (useSelector as jest.Mock).mockImplementation(mockedUseSelector<RootState>(StoreMock));
});
```
### useState
```
describe(`my suite`, () => {
  let setMyState: any;
  let myState: any;
  beforeAll(() => {
     // ! NOTE: make sure that in the component the syntax is React.useState and not useState
     // spy setState to check internal component state
     setMyState = jest.fn();
     jest.spyOn(React, 'useState').mockImplementation(() => [myState, setMyState]);
});

test(``, () => {
  // do something
  expect(setMyState).toHaveBeenLastCalledWith(MOCK);
 });
}
```

### useState (mock the first call of useState and then restore original)
```
const originalUseState = jest.requireActual('react').useState;
jest.mock('react', () => ({
  ...jest.requireActual('react'),
  useState: jest.fn(),
}));

 describe('happy scenario', () => {
    let useStateSpy: jest.SpyInstance;

    beforeEach(() => useStateSpy = jest.spyOn(React, 'useState'));

    afterEach(() => jest.restoreAllMocks());

    it('should render bla bla bla...', () => {
      // Arrange
      let isFirstUseStateCall = true;
      useStateSpy.mockImplementation((initialState: unknown) => {
        if (isFirstUseStateCall) {
          isFirstUseStateCall = false;
          return [false, () => undefined]; // mock values returned by the first call to useState
        }
        return originalUseState(initialState); // next calls to useState
      });
      const { getByText, ..... } = render(<SMyComponent />);

```

or when you need to mock 2nd and 3rd call and let the first as origibal behavior:
```
    const setDisplayTabsMock = jest.fn();
    const setErrorMessageMock = jest.fn();
    jest.spyOn(React, 'useState').mockImplementationOnce(React.useState); // keep original behavior
    jest.spyOn(React, 'useState').mockImplementationOnce(() => [true, setDisplayTabsMock]); // Mock displayTabs state
    jest.spyOn(React, 'useState').mockImplementationOnce(() => [null, setErrorMessageMock]); // Mock errorMessage state
```
### useNavigation (mocking a deep function)
```generally the following part must be in jest mock module file

jest.mock('@react-navigation/native', () => ({
  ...jest.requireActual('@react-navigation/native'),
  useRoute: jest.fn().mockImplementation(() => ({ params: {} })),
  useNavigation: jest.fn(() => ({
    navigate: jest.fn(),
  })),
}));

and the trick is:
const mockNavigate = jest.fn().mockImplementation(() => undefined);
  beforeAll(() => {
    (useNavigation as jest.Mock).mockImplementation(() => ({
      navigate: mockNavigate,  // <-- you can't write here directly navigate: jest.fn().mockImplementation(() => undefined);
    }));                       // it must be done separately, first define a mock implementation with mockNavigate and then bind it to navigate
  });
```
### useDispatch
```
jest.mock('react-redux', () => ({
  ...jest.requireActual<any>('react-redux'),
  useDispatch: jest.fn(() => () => undefined),
  useSelector: jest.fn(),
}));
```
if you have in you component for example:
```
dispatch(setBoostersOffer(boostersOffer));
```
then you will still be able to track the function called into the mocked dispatch by simply:
```
const setSpy = jest.spyOn(wbbSlice, 'setBoostersOffer'); //setBoostersOffer is the action called in the dispatch
expect(setSpy).toHaveBeenLastCalledWith(expectedResult);
```

### custom hook

```
import { useMyHook } from '@common/hooks/myHook.hook';


jest.mock('@common/hooks/myHook.hook, () => ({
  useMyHook: jest.fn()
}));

describe(`my suite`, ()=>{
   beforeEach(() => {
    (useMyHook as jest.Mock).mockImplementation(() => ({ key: "value" }));
  });

  afterEach(() => (useMyHook as jest.Mock).mockClear());

  test.....
})
```
### Test custom hook
https://dev.to/flexdinesh/react-hooks-test-custom-hooks-with-enzyme-40ib

# ToHaveBeenCalled
* expect(mySpy).toHaveBeenCalledWith('test', 99, expect.anything());
* expect(track).toHaveBeenCalledWith(
  expect.objectContaining({
   "action": "PublicationPage", 
   "category": "PublicationPage", 
   "label": "7",
   "name": "n/a",
   "intervalInMilliseconds": expect.toBeWithin(999, 1002)
  })
)
* When u need to inspect a complex object:
```
expect(mockSet).toHaveBeenCalledTimes(3);
let callArgs = mockSet.mock.calls[0]; // check the first call
expect(callArgs[0]).toBe(`${LOCAL_STORAGE_PREFIX}1`);
expect(JSON.parse(callArgs[1])).toEqual({ address: 'newAddress', time: expect.any(Number) });
```
### Exception thrown
```
expect(() => {
  // Code block that should throw error
}).toThrow(TypeError) // Or .toThrow('expectedErrorMessage')
```

# Mock a constant dynamically
https://mikeborozdin.com/post/changing-jest-mocks-between-tests/


# Mock a default module
```
file configuration.ts

export default () => ({
	NODE_ENV: process.env.NODE_ENV,
	DB_HOST: process.env.DB_HOST,
	DB_PORT: parseInt(process.env.DB_PORT ?? '5432', 10),
	DB_USER: process.env.DB_USER,
	DB_PASSWORD: process.env.DB_PASSWORD,
	DB_NAME: process.env.DB_NAME,
});

so in code you will use it like :

import configuration from '../../config/configuration';

configuration().NODE_ENV;

mock it like this when you need it in test file

jest.mock('../../config/configuration', () => {
	const actual = jest.requireActual('../../config/configuration');
	return {
		__esModule: true,
		default: () => ({
			...actual.default(),
			FF_PG_NATIVE: false,
		}),
	};
});
```
# Date

* code
```
export function isDateOlderThan(timestamp: string | number, offset = 1, unit?: ManipulateType): boolean {
  unit = unit ?? 'year';
  const givenDate = dayjs(timestamp);
  const currentDate = dayjs();
  const oneYearAgo = currentDate.subtract(offset, unit);

  return givenDate.isBefore(oneYearAgo) || givenDate.isSame(oneYearAgo, 'day');
}
```
* UT
```
import { ManipulateType } from 'dayjs';
import MockDate from 'mockdate';
import { isDateOlderThan } from '../dateTimeUtils';

describe('isDateOlderThan', () => {
  const mockCurrentDate = '2024-12-04T12:00:00Z';

  beforeEach(() => {
    MockDate.set(mockCurrentDate);
  });

  afterEach(() => {
    MockDate.reset();
  });

  it.each([
    // [timestamp, offset, unit, expected result]
    ['2023-12-04T12:00:00Z', 1, 'year', true], // Exactly one year ago
    ['2022-12-04T12:00:00Z', 1, 'year', true], // More than one year ago
    ['2024-12-03T12:00:00Z', 1, 'year', false], // Less than one year ago
    ['2024-12-04T12:00:00Z', 1, 'year', false], // Exactly today
    ['2024-11-04T12:00:00Z', 1, 'month', true], // Exactly one month ago
    ['2024-11-05T12:00:00Z', 1, 'month', false], // Less than one month ago
    ['2024-12-03T12:00:00Z', 1, 'day', true], // Exactly one day ago
    ['2024-12-03T23:59:59Z', 1, 'day', true], // Less than one day ago but same day
    ['2024-12-04T00:00:00Z', 1, 'day', false], // Exactly today
  ])('should return %s when timestamp is %s, offset is %d, and unit is %s', (timestamp, offset, unit, expected) => {
    expect(isDateOlderThan(timestamp, offset, unit as ManipulateType)).toBe(expected);
  });
});
```
* When working with date in the code, it is better to mock the date in the code, in order to have constant results:

```
const MOCK_ACTUAL_TIMESTAMP = 10000;

beforeEach(() => {
  jest.spyOn(Date, 'now').mockReturnValue(MOCK_ACTUAL_TIMESTAMP);
});

and then we can control the value of date in the tests:

const addresses = [
    { address: 'address1', time: Date.now() },
    { address: 'address2', time: Date.now() },
];
```
# Others
### Mock a child component
 * Neutralise children tag with default export:
```
jest.mock('../../../container/DeviceUpgrade/DeviceUpgradeModal', () => () => null);
```

 * With specific import
```
jest.mock('../../EditSearchLocation/EditSearchLocation', () => ({
  EditSearchLocation: () => null
}));
```
### Different ways to test an assert
 * Test part of object
```
expect(thumbIconComponent).toEqual(expect.objectContaining({ autoPlay: true, loop: false, style: { height: 30, width: 30 } }));
```
### timers - pause during a test to let a animation to be finished
```
    await new Promise((r) => setTimeout(r, 1000));
```
* Test specific argument of spy
```
// we test here only the 4th argument which has been prepared in the function 'getShopComponentsToRender'.
// the others arguments as passed 'as is' without transformation
expect(mockFn).toHaveBeenCalledWith(expect.anything(), expect.anything(), expect.anything(), { props: MOCK_SHOP_LANDER_PROPS }, expect.anything());
``` 
https://dev.to/flexdinesh/react-hooks-test-custom-hooks-with-enzyme-40ib

### Spy
* syntax to check only the X call of a spied function
```
expect(spyFetch.mock.calls[X][1]).toEqual(expect.objectContaining(expectedGetHeaderValue));
```
* checks only some arguments of the func. call
```
.toHaveBeenCalledWith(
    1,
    expect.anything(),
    expect.anything(),
    new RegExp('.*')
  );
```
* spy directly an exported function without canceling its real implementation
```

export const myExportedFunc = () => {....};

let spyDispatch: jest.SpyInstance | undefined;
etc...
spyDispatch = jest.fn(myExportedFunc);

expect(spyDispatch).toHaveBeenNthCalledWith(1, { ..... });
```
# Restore/reset

### jest.clearAllMocks() and clearMocks:[boolean]
Resets all the mocks usage data, not their implementation. In other words, it only replaces fn.mock.calls and fn.mock.instances properties of a jest mock function.

### jest.resetAllMocks() and the resetMocks:[boolean]
A superset of clearAllMocks() which also takes care of resetting the implementation to a no return function. In other words, it will replace the mock function with a new jest.fn(), not just its fn.mock.calls and fn.mock.instances.

### jest.restoreAllMocks() and restoreMocks:[boolean]
Similar to resetAllMocks(), with one very important difference. It restores the original implementation of "spies". So, it goes like "replace mocks with jest.fn(), but replace spies with their original implementation".

So, in cases where we manually assign things with jest.fn() (not spies), we have to take care of implementation restoration ourselves as jest won't be doing it.

### jest.resetModules() and resetModules:[boolean]
It resets Jest's module registry which is a cache for all required/imported modules. Jest will re-import any required module after a call to this. Imagine a clean slate without having to deal with all the mocked out modules in other tests.

### jest.resetModuleRegistry
It's just an alias for resetModules, see:
https://github.com/facebook/jest/blob/7f69176c/packages/jest-runtime/src/index.ts#L1147

See how clearing, resetting and restoring differ in action:
https://repl.it/@sepehr/jest-mock-api-reset-restore#jest-mock-apis.test.js

### Reestablish a module, previously mocked in general config file
jest-modules-mock.js
```
jest.mock('./src/state-mngt/store/configureStore', jest.fn().mockReturnValue({ store: mockStore.store }));

```

TestFile
```
import { store } from '../../../../state-mngt/store/configureStore';

jest.mock('../../../../state-mngt/store/configureStore', () => ({
   ...jest.requireActual<any>('../../../../state-mngt/store/configureStore'),
   store: {
	getState: jest.fn(), // won't do anything, but calling getState from the code (not from test file) won't fail
	dispatch: jest.fn()
	}
}));
```
...and if we need to give a special return value, different than the one existing add simply:
```
jest.spyOn(store, 'getState').mockImplementation(() => ({ shmReducer: initialState }));

```
# react-testing-library
```
 getByText: (text: string | RegExp) => ReactTestInstance;
 getByPlaceholderText: (placeholder: string | RegExp) => ReactTestInstance;
 getByDisplayValue: (value: string | RegExp) => ReactTestInstance;
 getByTestId: (testID: string | RegExp) => ReactTestInstance;
 getAllByTestId: (testID: string | RegExp) => Array<ReactTestInstance>;
 getAllByText: (text: string | RegExp) => Array<ReactTestInstance>;
 getAllByPlaceholderText: (
    placeholder: string | RegExp
  ) => Array<ReactTestInstance>;
 getAllByDisplayValue: (value: string | RegExp) => Array<ReactTestInstance>;
```
* use getBy... when you expect to find the object [and expect(...).tobeTruthy()], and queryBy... when you do not expect to find it [and expect(...).toBeNull()].

* use 'act' when the component contains a useEffect and we need to wait for end of useEffect, or any other promise to be resolved before assertion occurs.
```
import { act } from 'react-dom/test-utils';

await act(async () => {
   resultError = await sendOtcApi(mockSendOtcParams);
});

// web
await act(async () => {
    fireEvent.click(submitButton);
});

// mobile
act(() => {
    fireEvent(getByText('Test Title'), 'onOpen');
});
```
... or use waitFor with following import: 
```
import { waitFor } from '@testing-library/react-native';
 await waitFor(() => {
      expect(getByText('Test Title')).toBeTruthy();
      expect(getByText('Recent')).toBeTruthy();
      expect(getByText('location1')).toBeTruthy();
      expect(getByText('location2')).toBeTruthy();
    });
```

* how to use waitFor correctly + IMPORTANT RECOMEMNDATIONS TO READ: https://kentcdodds.com/blog/common-mistakes-with-react-testing-library

* use 'findByText' when you need to wait for the end of rendering (useEffect completion) before asserting for an element
```
e.g.
it('should open modal with one touch payment screen, on clicking on cta button', async () => {
      // Arrange
      const { getAllByRole, getByText, findByText } = component;
      const ctaButton = getAllByRole('button')?.[0];

      // Action
      fireEvent.press(ctaButton);
        
      const titleLabel = getByText('Make a payment');
      const paymentDue = await findByText('Pay Today, May 3'); //<== this label is rendered upon a fetch query result so we need to wait for 
the end of the rendering function before searching it

      // Assert
      expect(titleLabel).toBeTruthy();
      expect(paymentDue).toBeTruthy();
    });
```

### Force ui render
```
// force UI render
fireEvent(swipeButton, 'layout', {
   nativeEvent: { layout: { width: 100 } },
});
```
### it.each
```
 import * as homeUnauthenticatedConst from '../../../bla bla bla';

 jest.mock('./../../../models/homeUnauthenticated.const', () => ({
   __esModule: true,
   IS_NOT_MAX_FONT_SIZE_MULTIPLIER: null,
 }));

 const mockConfig = homeUnauthenticatedConst as { IS_NOT_MAX_FONT_SIZE_MULTIPLIER: boolean };

 describe('getGradientImageHeight', () => {
    it.each`
      firsTime | isNotMaxFontSizeMultiplier | expected
      ${true}  | ${true}                    | ${400}
      ${false} | ${true}                    | ${300}
      ${true}  | ${false}                   | ${600}
      ${false} | ${false}                   | ${300}
    `('should return %d when showEula is %s and IS_NOT_MAX_FONT_SIZE_MULTIPLIER is %s', ({ firsTime, isNotMaxFontSizeMultiplier, expected }) => {
      // Arrange
      mockConfig.IS_NOT_MAX_FONT_SIZE_MULTIPLIER = isNotMaxFontSizeMultiplier;
      // Act
      const result = getGradientImageHeight(firsTime);
      // Assert
      expect(result).toBe(expected);
    });
  });


describe('splitPriorityFilters', () => {
		it.each`
			description                                         | filters                                                          | priorityFields | expectedPrioritized             | expectedNonPrioritized
			${'returns empty arrays when filters is empty'}     | ${{}}                                                            | ${[]}          | ${[]}                           | ${[]}
			${'splits keys correctly into prioritized and non'} | ${{ a: 1, b: 2, c: 3 }}                                          | ${['a', 'c']}  | ${[['a', 1], ['c', 3]]}         | ${[['b', 2]]}
			${'ignores falsy values and "limit" key'}           | ${{ a: 1, b: 0, c: '', d: false, e: null, limit: 10, f: 'ok' }}  | ${['a', 'f']}  | ${[['a', 1], ['f', 'ok']]}      | ${[['b', 0], ['c', ''], ['d', false]]}
			${'all keys prioritized'}                           | ${{ x: 'foo', y: 'bar' }}                                        | ${['x', 'y']}  | ${[['x', 'foo'], ['y', 'bar']]} | ${[]}
			${'all keys non-prioritized'}                       | ${{ m: 1, n: 2 }}                                                | ${[]}          | ${[]}                           | ${[['m', 1], ['n', 2]]}
			${'handles mixed types'}                            | ${{ a: 1, b: 'str', c: true, d: undefined, e: null }}            | ${['b', 'c']}  | ${[['b', 'str'], ['c', true]]}  | ${[['a', 1]]}
			${'prioritized order matches priorityFields order'} | ${{ a: 1, b: 2, c: 3 }}                                          | ${['c', 'a']}  | ${[['c', 3], ['a', 1]]}         | ${[['b', 2]]}
			${'ignores falsy values and "extent" key'}          | ${{ a: 1, b: 0, c: '', d: false, e: null, extent: {}, f: 'ok' }} | ${['a', 'f']}  | ${[['a', 1], ['f', 'ok']]}      | ${[['b', 0], ['c', ''], ['d', false]]}
		`('$description', ({ filters, priorityFields, expectedPrioritized, expectedNonPrioritized }) => {
			// Act
			const [prioritized, nonPrioritized] = splitPriorityFilters(filters, priorityFields);

			// Assert
			expect(prioritized).toEqual(expectedPrioritized);
			expect(nonPrioritized).toEqual(expectedNonPrioritized);
		});
	});
```
### Helpers functions
* toHaveStyle()
* .not.toHaveProperty
* if you work with styled-component you can use:```expect(mfaByEmailButton).toHaveStyleRule('margin-bottom', '1rem');``` 
* use textContent rather than innerHTML
* instead of writing this:
```
const myMockProps = cloneDeep(mockProps);
myMockProps.deviceUpgradePayload.content.wireless.devices['pkey12038'].variants['sku1000482'].applicableInsurances = ['prod10350232'];
```
prefer this:
```
import produce from 'immer';

const myMockProps = produce(mockProps, draftProps => {
   draftProps.deviceUpgradePayload.content.wireless.devices['pkey12038'].variants['sku1000482'].applicableInsurances = ['prod10350232'];
});
```

* check disabled button
```
expect(submitButton).toHaveStyle({'background': '#e2e1e6'});
expect(submitButton).toBeDisabled(); [add import '@testing-library/jest-dom';]

```

* setup
```
function setup(overrides: Partial<InsuranceComponentProps>) {
  const myMockProps = produce(Object.assign)(mockedProps, overrides);
  return render(<InsuranceComponent {...myMockProps} />);
}
```
### Breakpoints out of sync

jest --clearCache