Ez ilyen latorc lap

Pöll

```ts
  useEffect(() => {
    setFormProperties({
      action: handleSubmit(handleNext),
      isComplete: isComplete,
      isLoading: false,
    });
  }, [handleSubmit, isComplete, handleNext, setFormProperties]);
```