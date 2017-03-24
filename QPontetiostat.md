When an instance of QPontentiostat is created, an instance of Potentiostat object is created on the heap inside QPotetionstat's constructor. Member variable rpPstat of QPotentiostat is a pointer that points to the instance. Potentiostat object creates all COM interfaces needed to start an experiment and acquire data. After QPotentiostat construction if will start polling every second device count of Potentiostat. When the potentiostat is detected the polling stops and signal is emitted that potentiostat is connected to the application PC. After that user of QPotentiostat has to 

1. Open potentiostat
2. Configure potentiostat
3. Configure step signal
4. Start the experiment

Once experiment is started QPotentiostat will poll for data via method calls to Potentiostat. During the experiment you can stop the experiment completly or pause it.                    