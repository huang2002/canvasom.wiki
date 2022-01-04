# Utils

```ts
/**
 * Utilities.
 */
namespace Utils {

    /**
     * Constants.
     */
    namespace Constants {
        /**
         * `'rgba(0,0,0,0)'`
         */
        const TRANSPARENT = "rgba(0,0,0,0)";
        /**
         * `Math.PI`
         */
        const PI: number;
        /**
         * `Math.PI / 2`
         */
        const HALF_PI: number;
        /**
         * `Math.PI / 2 * 3`
         */
        const THREE_HALVES_PI: number;
        /**
         * `Math.PI * 2`
         */
        const TWO_PI: number;
        /**
         * Whether the device supports touch events.
         * (`navigator.maxTouchPoints > 0`)
         */
        const SUPPORTS_TOUCH_EVENTS: boolean;
    }

    /**
     * Map the given event type to a listener description dict.
     */
    type EventListeners<EventType extends Event> = {
        [Name in EventType['name']]: (EventListener<SelectEvent<EventType, Name>> | ListenerRecord<SelectEvent<EventType, Name>>);
    };

    /**
     * Emits an event following the given target path.
     * (From the last one to the first one;
     * stops if the event is stopped by `event.stop`.)
     */
    const bubbleEvent: (event: CanvasNodeEvent, targetPath: CanvasNode[]) => void;
}
```
