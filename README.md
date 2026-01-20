
```
ClinicPro
├─ Backend - NodeJS
│  ├─ Backend - NodeJS
│  │  ├─ .DS_Store
│  │  ├─ .env
│  │  ├─ .env.example
│  │  ├─ nodemon.json
│  │  ├─ package-lock.json
│  │  ├─ package.json
│  │  ├─ README.md
│  │  ├─ server.log
│  │  ├─ src
│  │  │  ├─ .DS_Store
│  │  │  ├─ config
│  │  │  │  ├─ database.ts
│  │  │  │  └─ swagger.ts
│  │  │  ├─ controllers
│  │  │  │  ├─ aiTestAnalysisController.ts
│  │  │  │  ├─ aiTestComparisonController.ts
│  │  │  │  ├─ analyticsController.ts
│  │  │  │  ├─ appointmentController.ts
│  │  │  │  ├─ clinicController.ts
│  │  │  │  ├─ dashboardController.ts
│  │  │  │  ├─ departmentController.ts
│  │  │  │  ├─ expenseController.ts
│  │  │  │  ├─ index.ts
│  │  │  │  ├─ inventoryController.ts
│  │  │  │  ├─ invoiceController.ts
│  │  │  │  ├─ labVendorController.ts
│  │  │  │  ├─ leadController.ts
│  │  │  │  ├─ medicalRecordController.ts
│  │  │  │  ├─ odontogramController.ts
│  │  │  │  ├─ patientController.ts
│  │  │  │  ├─ paymentController.ts
│  │  │  │  ├─ payrollController.ts
│  │  │  │  ├─ performanceController.ts
│  │  │  │  ├─ permissionController.ts
│  │  │  │  ├─ prescriptionController.ts
│  │  │  │  ├─ receptionistController.ts
│  │  │  │  ├─ roleController.ts
│  │  │  │  ├─ sampleTypeController.ts
│  │  │  │  ├─ serviceController.ts
│  │  │  │  ├─ settingsController.ts
│  │  │  │  ├─ testCategoryController.ts
│  │  │  │  ├─ testController.ts
│  │  │  │  ├─ testMethodologyController.ts
│  │  │  │  ├─ testReportController.ts
│  │  │  │  ├─ trainingController.ts
│  │  │  │  ├─ turnaroundTimeController.ts
│  │  │  │  ├─ userClinicController.ts
│  │  │  │  ├─ userController.ts
│  │  │  │  └─ xrayAnalysisController.ts
│  │  │  ├─ docs
│  │  │  │  ├─ .DS_Store
│  │  │  │  └─ swagger.yaml
│  │  │  ├─ middleware
│  │  │  │  ├─ auth.ts
│  │  │  │  ├─ autoPermission.ts
│  │  │  │  ├─ clinicContext.ts
│  │  │  │  └─ permission.ts
│  │  │  ├─ migrations
│  │  │  │  ├─ addClinicIdToDepartments.ts
│  │  │  │  ├─ addClinicIdToInventory.ts
│  │  │  │  ├─ addClinicIdToInvoicesAndPayments.ts
│  │  │  │  ├─ addClinicIdToLabVendors.ts
│  │  │  │  └─ addClinicIdToServices.ts
│  │  │  ├─ models
│  │  │  │  ├─ AITestAnalysis.ts
│  │  │  │  ├─ AITestComparison.ts
│  │  │  │  ├─ Appointment.ts
│  │  │  │  ├─ Clinic.ts
│  │  │  │  ├─ Department.ts
│  │  │  │  ├─ Expense.ts
│  │  │  │  ├─ index.ts
│  │  │  │  ├─ Inventory.ts
│  │  │  │  ├─ Invoice.ts
│  │  │  │  ├─ LabVendor.ts
│  │  │  │  ├─ Lead.ts
│  │  │  │  ├─ MedicalRecord.ts
│  │  │  │  ├─ Odontogram.ts
│  │  │  │  ├─ Patient.ts
│  │  │  │  ├─ Payment.ts
│  │  │  │  ├─ Payroll.ts
│  │  │  │  ├─ Permission.ts
│  │  │  │  ├─ Prescription.ts
│  │  │  │  ├─ Role.ts
│  │  │  │  ├─ SampleType.ts
│  │  │  │  ├─ Service.ts
│  │  │  │  ├─ Settings.ts
│  │  │  │  ├─ Test.ts
│  │  │  │  ├─ TestCategory.ts
│  │  │  │  ├─ TestMethodology.ts
│  │  │  │  ├─ TestReport.ts
│  │  │  │  ├─ Training.ts
│  │  │  │  ├─ TrainingProgress.ts
│  │  │  │  ├─ TurnaroundTime.ts
│  │  │  │  ├─ User.ts
│  │  │  │  ├─ UserClinic.ts
│  │  │  │  └─ XrayAnalysis.ts
│  │  │  ├─ routes
│  │  │  │  ├─ aiTestAnalysisRoutes.ts
│  │  │  │  ├─ aiTestComparisonRoutes.ts
│  │  │  │  ├─ analyticsRoutes.ts
│  │  │  │  ├─ appointmentRoutes.ts
│  │  │  │  ├─ authRoutes.ts
│  │  │  │  ├─ clinicRoutes.ts
│  │  │  │  ├─ dashboardRoutes.ts
│  │  │  │  ├─ departmentRoutes.ts
│  │  │  │  ├─ expenseRoutes.ts
│  │  │  │  ├─ index.ts
│  │  │  │  ├─ inventoryRoutes.ts
│  │  │  │  ├─ invoiceRoutes.ts
│  │  │  │  ├─ labVendorRoutes.ts
│  │  │  │  ├─ leadRoutes.ts
│  │  │  │  ├─ medicalRecordRoutes.ts
│  │  │  │  ├─ odontogramRoutes.ts
│  │  │  │  ├─ patientRoutes.ts
│  │  │  │  ├─ paymentRoutes.ts
│  │  │  │  ├─ payrollRoutes.ts
│  │  │  │  ├─ performanceRoutes.ts
│  │  │  │  ├─ permissionRoutes.ts
│  │  │  │  ├─ prescriptionRoutes.ts
│  │  │  │  ├─ publicRoutes.ts
│  │  │  │  ├─ receptionistRoutes.ts
│  │  │  │  ├─ roleRoutes.ts
│  │  │  │  ├─ sampleTypeRoutes.ts
│  │  │  │  ├─ serviceRoutes.ts
│  │  │  │  ├─ settingsRoutes.ts
│  │  │  │  ├─ testCategoryRoutes.ts
│  │  │  │  ├─ testMethodologyRoutes.ts
│  │  │  │  ├─ testReportRoutes.ts
│  │  │  │  ├─ testRoutes.ts
│  │  │  │  ├─ trainingRoutes.ts
│  │  │  │  ├─ turnaroundTimeRoutes.ts
│  │  │  │  ├─ userClinicRoutes.ts
│  │  │  │  ├─ userRoutes.ts
│  │  │  │  └─ xrayAnalysisRoutes.ts
│  │  │  ├─ seeds
│  │  │  │  ├─ .DS_Store
│  │  │  │  ├─ clinicSeeder.ts
│  │  │  │  ├─ dataSeeder.ts
│  │  │  │  ├─ index.ts
│  │  │  │  ├─ odontogramSeeder.ts
│  │  │  │  ├─ permissionSeeder.ts
│  │  │  │  ├─ permissionSystemSeeder.ts
│  │  │  │  ├─ roleSeeder.ts
│  │  │  │  └─ userSeeder.ts
│  │  │  ├─ server.ts
│  │  │  ├─ types
│  │  │  │  └─ express.ts
│  │  │  └─ utils
│  │  │     ├─ currency.ts
│  │  │     └─ s3.ts
│  │  ├─ tsconfig.json
│  │  └─ uploads
│  │     ├─ .DS_Store
│  │     ├─ ai-test-comparisons
│  │     │  ├─ comparison-report-1755305082573-884323944.pdf
│  │     │  ├─ comparison-report-1755305082573-992080251.pdf
│  │     │  ├─ comparison-report-1755305092247-337869334.pdf
│  │     │  ├─ comparison-report-1755305092247-804075577.pdf
│  │     │  ├─ comparison-report-1755305112588-710606833.pdf
│  │     │  ├─ comparison-report-1755305112589-94338410.pdf
│  │     │  ├─ comparison-report-1755305326852-208613473.pdf
│  │     │  ├─ comparison-report-1755305326852-421950378.pdf
│  │     │  ├─ comparison-report-1755305364378-717202310.pdf
│  │     │  ├─ comparison-report-1755305364380-592898026.pdf
│  │     │  ├─ comparison-report-1755305635364-436485302.pdf
│  │     │  ├─ comparison-report-1755305635364-877794991.pdf
│  │     │  ├─ comparison-report-1755306116044-203392778.pdf
│  │     │  └─ comparison-report-1755306116045-225918496.pdf
│  │     ├─ ai-test-reports
│  │     │  ├─ test-report-1755264864196-635751861.pdf
│  │     │  ├─ test-report-1755265761193-668816095.pdf
│  │     │  ├─ test-report-1755265816986-504523024.png
│  │     │  ├─ test-report-1755265907974-802110243.pdf
│  │     │  ├─ test-report-1755266000151-383904673.pdf
│  │     │  ├─ test-report-1755266503838-396334266.png
│  │     │  ├─ test-report-1755267265064-525438600.png
│  │     │  ├─ test-report-1755267292759-457831226.png
│  │     │  └─ test-report-1755267514086-796221487.png
│  │     ├─ avatars
│  │     │  └─ avatar-1753970049151-717690210.png
│  │     └─ xrays
│  │        ├─ .DS_Store
│  │        ├─ xray-1753330851410-469132021.jpg
│  │        ├─ xray-1753332170194-676634492.jpeg
│  │        └─ xray-1755236395379-471655553.jpg
│  └─ __MACOSX
│     └─ Backend - NodeJS
│        ├─ ._.DS_Store
│        ├─ ._.env.example
│        ├─ ._nodemon.json
│        ├─ ._package-lock.json
│        ├─ ._package.json
│        ├─ ._README.md
│        ├─ ._server.log
│        ├─ ._src
│        ├─ ._tsconfig.json
│        ├─ ._uploads
│        ├─ src
│        │  ├─ ._.DS_Store
│        │  ├─ ._config
│        │  ├─ ._controllers
│        │  ├─ ._docs
│        │  ├─ ._middleware
│        │  ├─ ._migrations
│        │  ├─ ._models
│        │  ├─ ._routes
│        │  ├─ ._seeds
│        │  ├─ ._server.ts
│        │  ├─ ._types
│        │  ├─ ._utils
│        │  ├─ config
│        │  │  ├─ ._database.ts
│        │  │  └─ ._swagger.ts
│        │  ├─ controllers
│        │  │  ├─ ._aiTestAnalysisController.ts
│        │  │  ├─ ._aiTestComparisonController.ts
│        │  │  ├─ ._analyticsController.ts
│        │  │  ├─ ._appointmentController.ts
│        │  │  ├─ ._clinicController.ts
│        │  │  ├─ ._dashboardController.ts
│        │  │  ├─ ._departmentController.ts
│        │  │  ├─ ._expenseController.ts
│        │  │  ├─ ._index.ts
│        │  │  ├─ ._inventoryController.ts
│        │  │  ├─ ._invoiceController.ts
│        │  │  ├─ ._labVendorController.ts
│        │  │  ├─ ._leadController.ts
│        │  │  ├─ ._medicalRecordController.ts
│        │  │  ├─ ._odontogramController.ts
│        │  │  ├─ ._patientController.ts
│        │  │  ├─ ._paymentController.ts
│        │  │  ├─ ._payrollController.ts
│        │  │  ├─ ._performanceController.ts
│        │  │  ├─ ._permissionController.ts
│        │  │  ├─ ._prescriptionController.ts
│        │  │  ├─ ._receptionistController.ts
│        │  │  ├─ ._roleController.ts
│        │  │  ├─ ._sampleTypeController.ts
│        │  │  ├─ ._serviceController.ts
│        │  │  ├─ ._settingsController.ts
│        │  │  ├─ ._testCategoryController.ts
│        │  │  ├─ ._testController.ts
│        │  │  ├─ ._testMethodologyController.ts
│        │  │  ├─ ._testReportController.ts
│        │  │  ├─ ._trainingController.ts
│        │  │  ├─ ._turnaroundTimeController.ts
│        │  │  ├─ ._userClinicController.ts
│        │  │  ├─ ._userController.ts
│        │  │  └─ ._xrayAnalysisController.ts
│        │  ├─ docs
│        │  │  ├─ ._.DS_Store
│        │  │  └─ ._swagger.yaml
│        │  ├─ middleware
│        │  │  ├─ ._auth.ts
│        │  │  ├─ ._autoPermission.ts
│        │  │  ├─ ._clinicContext.ts
│        │  │  └─ ._permission.ts
│        │  ├─ migrations
│        │  │  ├─ ._addClinicIdToDepartments.ts
│        │  │  ├─ ._addClinicIdToInventory.ts
│        │  │  ├─ ._addClinicIdToInvoicesAndPayments.ts
│        │  │  ├─ ._addClinicIdToLabVendors.ts
│        │  │  └─ ._addClinicIdToServices.ts
│        │  ├─ models
│        │  │  ├─ ._AITestAnalysis.ts
│        │  │  ├─ ._AITestComparison.ts
│        │  │  ├─ ._Appointment.ts
│        │  │  ├─ ._Clinic.ts
│        │  │  ├─ ._Department.ts
│        │  │  ├─ ._Expense.ts
│        │  │  ├─ ._index.ts
│        │  │  ├─ ._Inventory.ts
│        │  │  ├─ ._Invoice.ts
│        │  │  ├─ ._LabVendor.ts
│        │  │  ├─ ._Lead.ts
│        │  │  ├─ ._MedicalRecord.ts
│        │  │  ├─ ._Odontogram.ts
│        │  │  ├─ ._Patient.ts
│        │  │  ├─ ._Payment.ts
│        │  │  ├─ ._Payroll.ts
│        │  │  ├─ ._Permission.ts
│        │  │  ├─ ._Prescription.ts
│        │  │  ├─ ._Role.ts
│        │  │  ├─ ._SampleType.ts
│        │  │  ├─ ._Service.ts
│        │  │  ├─ ._Settings.ts
│        │  │  ├─ ._Test.ts
│        │  │  ├─ ._TestCategory.ts
│        │  │  ├─ ._TestMethodology.ts
│        │  │  ├─ ._TestReport.ts
│        │  │  ├─ ._Training.ts
│        │  │  ├─ ._TrainingProgress.ts
│        │  │  ├─ ._TurnaroundTime.ts
│        │  │  ├─ ._User.ts
│        │  │  ├─ ._UserClinic.ts
│        │  │  └─ ._XrayAnalysis.ts
│        │  ├─ routes
│        │  │  ├─ ._aiTestAnalysisRoutes.ts
│        │  │  ├─ ._aiTestComparisonRoutes.ts
│        │  │  ├─ ._analyticsRoutes.ts
│        │  │  ├─ ._appointmentRoutes.ts
│        │  │  ├─ ._authRoutes.ts
│        │  │  ├─ ._clinicRoutes.ts
│        │  │  ├─ ._dashboardRoutes.ts
│        │  │  ├─ ._departmentRoutes.ts
│        │  │  ├─ ._expenseRoutes.ts
│        │  │  ├─ ._index.ts
│        │  │  ├─ ._inventoryRoutes.ts
│        │  │  ├─ ._invoiceRoutes.ts
│        │  │  ├─ ._labVendorRoutes.ts
│        │  │  ├─ ._leadRoutes.ts
│        │  │  ├─ ._medicalRecordRoutes.ts
│        │  │  ├─ ._odontogramRoutes.ts
│        │  │  ├─ ._patientRoutes.ts
│        │  │  ├─ ._paymentRoutes.ts
│        │  │  ├─ ._payrollRoutes.ts
│        │  │  ├─ ._performanceRoutes.ts
│        │  │  ├─ ._permissionRoutes.ts
│        │  │  ├─ ._prescriptionRoutes.ts
│        │  │  ├─ ._publicRoutes.ts
│        │  │  ├─ ._receptionistRoutes.ts
│        │  │  ├─ ._roleRoutes.ts
│        │  │  ├─ ._sampleTypeRoutes.ts
│        │  │  ├─ ._serviceRoutes.ts
│        │  │  ├─ ._settingsRoutes.ts
│        │  │  ├─ ._testCategoryRoutes.ts
│        │  │  ├─ ._testMethodologyRoutes.ts
│        │  │  ├─ ._testReportRoutes.ts
│        │  │  ├─ ._testRoutes.ts
│        │  │  ├─ ._trainingRoutes.ts
│        │  │  ├─ ._turnaroundTimeRoutes.ts
│        │  │  ├─ ._userClinicRoutes.ts
│        │  │  ├─ ._userRoutes.ts
│        │  │  └─ ._xrayAnalysisRoutes.ts
│        │  ├─ seeds
│        │  │  ├─ ._.DS_Store
│        │  │  ├─ ._clinicSeeder.ts
│        │  │  ├─ ._dataSeeder.ts
│        │  │  ├─ ._index.ts
│        │  │  ├─ ._odontogramSeeder.ts
│        │  │  ├─ ._permissionSeeder.ts
│        │  │  ├─ ._permissionSystemSeeder.ts
│        │  │  ├─ ._roleSeeder.ts
│        │  │  └─ ._userSeeder.ts
│        │  ├─ types
│        │  │  └─ ._express.ts
│        │  └─ utils
│        │     ├─ ._currency.ts
│        │     └─ ._s3.ts
│        └─ uploads
│           ├─ ._.DS_Store
│           ├─ ._ai-test-comparisons
│           ├─ ._ai-test-reports
│           ├─ ._avatars
│           ├─ ._xrays
│           ├─ ai-test-comparisons
│           │  ├─ ._comparison-report-1755305082573-884323944.pdf
│           │  ├─ ._comparison-report-1755305082573-992080251.pdf
│           │  ├─ ._comparison-report-1755305092247-337869334.pdf
│           │  ├─ ._comparison-report-1755305092247-804075577.pdf
│           │  ├─ ._comparison-report-1755305112588-710606833.pdf
│           │  ├─ ._comparison-report-1755305112589-94338410.pdf
│           │  ├─ ._comparison-report-1755305326852-208613473.pdf
│           │  ├─ ._comparison-report-1755305326852-421950378.pdf
│           │  ├─ ._comparison-report-1755305364378-717202310.pdf
│           │  ├─ ._comparison-report-1755305364380-592898026.pdf
│           │  ├─ ._comparison-report-1755305635364-436485302.pdf
│           │  ├─ ._comparison-report-1755305635364-877794991.pdf
│           │  ├─ ._comparison-report-1755306116044-203392778.pdf
│           │  └─ ._comparison-report-1755306116045-225918496.pdf
│           ├─ ai-test-reports
│           │  ├─ ._test-report-1755264864196-635751861.pdf
│           │  ├─ ._test-report-1755265761193-668816095.pdf
│           │  ├─ ._test-report-1755265816986-504523024.png
│           │  ├─ ._test-report-1755265907974-802110243.pdf
│           │  ├─ ._test-report-1755266000151-383904673.pdf
│           │  ├─ ._test-report-1755266503838-396334266.png
│           │  ├─ ._test-report-1755267265064-525438600.png
│           │  ├─ ._test-report-1755267292759-457831226.png
│           │  └─ ._test-report-1755267514086-796221487.png
│           ├─ avatars
│           │  └─ ._avatar-1753970049151-717690210.png
│           └─ xrays
│              ├─ ._.DS_Store
│              ├─ ._xray-1753330851410-469132021.jpg
│              ├─ ._xray-1753332170194-676634492.jpeg
│              └─ ._xray-1755236395379-471655553.jpg
├─ Documentation
│  ├─ Documentation
│  │  ├─ .DS_Store
│  │  ├─ Backend - NodeJS
│  │  │  ├─ .DS_Store
│  │  │  ├─ assets
│  │  │  │  ├─ .DS_Store
│  │  │  │  ├─ blueprint-css
│  │  │  │  │  ├─ .DS_Store
│  │  │  │  │  ├─ ie.css
│  │  │  │  │  ├─ plugins
│  │  │  │  │  │  ├─ .DS_Store
│  │  │  │  │  │  ├─ buttons
│  │  │  │  │  │  │  ├─ icons
│  │  │  │  │  │  │  │  ├─ cross.png
│  │  │  │  │  │  │  │  ├─ key.png
│  │  │  │  │  │  │  │  └─ tick.png
│  │  │  │  │  │  │  ├─ readme.txt
│  │  │  │  │  │  │  └─ screen.css
│  │  │  │  │  │  ├─ fancy-type
│  │  │  │  │  │  │  ├─ readme.txt
│  │  │  │  │  │  │  └─ screen.css
│  │  │  │  │  │  ├─ link-icons
│  │  │  │  │  │  │  ├─ icons
│  │  │  │  │  │  │  │  ├─ doc.png
│  │  │  │  │  │  │  │  ├─ email.png
│  │  │  │  │  │  │  │  ├─ external.png
│  │  │  │  │  │  │  │  ├─ feed.png
│  │  │  │  │  │  │  │  ├─ im.png
│  │  │  │  │  │  │  │  ├─ pdf.png
│  │  │  │  │  │  │  │  ├─ visited.png
│  │  │  │  │  │  │  │  └─ xls.png
│  │  │  │  │  │  │  ├─ readme.txt
│  │  │  │  │  │  │  └─ screen.css
│  │  │  │  │  │  └─ rtl
│  │  │  │  │  │     ├─ readme.txt
│  │  │  │  │  │     └─ screen.css
│  │  │  │  │  ├─ print.css
│  │  │  │  │  ├─ screen.css
│  │  │  │  │  └─ src
│  │  │  │  │     ├─ forms.css
│  │  │  │  │     ├─ grid.css
│  │  │  │  │     ├─ grid.png
│  │  │  │  │     ├─ ie.css
│  │  │  │  │     ├─ print.css
│  │  │  │  │     ├─ reset.css
│  │  │  │  │     └─ typography.css
│  │  │  │  └─ images
│  │  │  │     └─ htmlstructure.png
│  │  │  └─ index.html
│  │  └─ Frontend - ReactJS
│  │     ├─ .DS_Store
│  │     ├─ assets
│  │     │  ├─ .DS_Store
│  │     │  ├─ blueprint-css
│  │     │  │  ├─ .DS_Store
│  │     │  │  ├─ ie.css
│  │     │  │  ├─ plugins
│  │     │  │  │  ├─ .DS_Store
│  │     │  │  │  ├─ buttons
│  │     │  │  │  │  ├─ icons
│  │     │  │  │  │  │  ├─ cross.png
│  │     │  │  │  │  │  ├─ key.png
│  │     │  │  │  │  │  └─ tick.png
│  │     │  │  │  │  ├─ readme.txt
│  │     │  │  │  │  └─ screen.css
│  │     │  │  │  ├─ fancy-type
│  │     │  │  │  │  ├─ readme.txt
│  │     │  │  │  │  └─ screen.css
│  │     │  │  │  ├─ link-icons
│  │     │  │  │  │  ├─ icons
│  │     │  │  │  │  │  ├─ doc.png
│  │     │  │  │  │  │  ├─ email.png
│  │     │  │  │  │  │  ├─ external.png
│  │     │  │  │  │  │  ├─ feed.png
│  │     │  │  │  │  │  ├─ im.png
│  │     │  │  │  │  │  ├─ pdf.png
│  │     │  │  │  │  │  ├─ visited.png
│  │     │  │  │  │  │  └─ xls.png
│  │     │  │  │  │  ├─ readme.txt
│  │     │  │  │  │  └─ screen.css
│  │     │  │  │  └─ rtl
│  │     │  │  │     ├─ readme.txt
│  │     │  │  │     └─ screen.css
│  │     │  │  ├─ print.css
│  │     │  │  ├─ screen.css
│  │     │  │  └─ src
│  │     │  │     ├─ forms.css
│  │     │  │     ├─ grid.css
│  │     │  │     ├─ grid.png
│  │     │  │     ├─ ie.css
│  │     │  │     ├─ print.css
│  │     │  │     ├─ reset.css
│  │     │  │     └─ typography.css
│  │     │  └─ images
│  │     │     └─ htmlstructure.png
│  │     └─ index.html
│  └─ __MACOSX
│     └─ Documentation
│        ├─ ._.DS_Store
│        ├─ ._Backend - NodeJS
│        ├─ ._Frontend - ReactJS
│        ├─ Backend - NodeJS
│        │  ├─ ._.DS_Store
│        │  ├─ ._assets
│        │  ├─ ._index.html
│        │  └─ assets
│        │     ├─ ._.DS_Store
│        │     ├─ ._blueprint-css
│        │     ├─ ._images
│        │     ├─ blueprint-css
│        │     │  ├─ ._.DS_Store
│        │     │  ├─ ._ie.css
│        │     │  ├─ ._plugins
│        │     │  ├─ ._print.css
│        │     │  ├─ ._screen.css
│        │     │  ├─ ._src
│        │     │  ├─ plugins
│        │     │  │  ├─ ._.DS_Store
│        │     │  │  ├─ ._buttons
│        │     │  │  ├─ ._fancy-type
│        │     │  │  ├─ ._link-icons
│        │     │  │  ├─ ._rtl
│        │     │  │  ├─ buttons
│        │     │  │  │  ├─ ._icons
│        │     │  │  │  ├─ ._readme.txt
│        │     │  │  │  ├─ ._screen.css
│        │     │  │  │  └─ icons
│        │     │  │  │     ├─ ._cross.png
│        │     │  │  │     ├─ ._key.png
│        │     │  │  │     └─ ._tick.png
│        │     │  │  ├─ fancy-type
│        │     │  │  │  ├─ ._readme.txt
│        │     │  │  │  └─ ._screen.css
│        │     │  │  ├─ link-icons
│        │     │  │  │  ├─ ._icons
│        │     │  │  │  ├─ ._readme.txt
│        │     │  │  │  ├─ ._screen.css
│        │     │  │  │  └─ icons
│        │     │  │  │     ├─ ._doc.png
│        │     │  │  │     ├─ ._email.png
│        │     │  │  │     ├─ ._external.png
│        │     │  │  │     ├─ ._feed.png
│        │     │  │  │     ├─ ._im.png
│        │     │  │  │     ├─ ._pdf.png
│        │     │  │  │     ├─ ._visited.png
│        │     │  │  │     └─ ._xls.png
│        │     │  │  └─ rtl
│        │     │  │     ├─ ._readme.txt
│        │     │  │     └─ ._screen.css
│        │     │  └─ src
│        │     │     ├─ ._forms.css
│        │     │     ├─ ._grid.css
│        │     │     ├─ ._grid.png
│        │     │     ├─ ._ie.css
│        │     │     ├─ ._print.css
│        │     │     ├─ ._reset.css
│        │     │     └─ ._typography.css
│        │     └─ images
│        │        └─ ._htmlstructure.png
│        └─ Frontend - ReactJS
│           ├─ ._.DS_Store
│           ├─ ._assets
│           ├─ ._index.html
│           └─ assets
│              ├─ ._.DS_Store
│              ├─ ._blueprint-css
│              ├─ ._images
│              ├─ blueprint-css
│              │  ├─ ._.DS_Store
│              │  ├─ ._ie.css
│              │  ├─ ._plugins
│              │  ├─ ._print.css
│              │  ├─ ._screen.css
│              │  ├─ ._src
│              │  ├─ plugins
│              │  │  ├─ ._.DS_Store
│              │  │  ├─ ._buttons
│              │  │  ├─ ._fancy-type
│              │  │  ├─ ._link-icons
│              │  │  ├─ ._rtl
│              │  │  ├─ buttons
│              │  │  │  ├─ ._icons
│              │  │  │  ├─ ._readme.txt
│              │  │  │  ├─ ._screen.css
│              │  │  │  └─ icons
│              │  │  │     ├─ ._cross.png
│              │  │  │     ├─ ._key.png
│              │  │  │     └─ ._tick.png
│              │  │  ├─ fancy-type
│              │  │  │  ├─ ._readme.txt
│              │  │  │  └─ ._screen.css
│              │  │  ├─ link-icons
│              │  │  │  ├─ ._icons
│              │  │  │  ├─ ._readme.txt
│              │  │  │  ├─ ._screen.css
│              │  │  │  └─ icons
│              │  │  │     ├─ ._doc.png
│              │  │  │     ├─ ._email.png
│              │  │  │     ├─ ._external.png
│              │  │  │     ├─ ._feed.png
│              │  │  │     ├─ ._im.png
│              │  │  │     ├─ ._pdf.png
│              │  │  │     ├─ ._visited.png
│              │  │  │     └─ ._xls.png
│              │  │  └─ rtl
│              │  │     ├─ ._readme.txt
│              │  │     └─ ._screen.css
│              │  └─ src
│              │     ├─ ._forms.css
│              │     ├─ ._grid.css
│              │     ├─ ._grid.png
│              │     ├─ ._ie.css
│              │     ├─ ._print.css
│              │     ├─ ._reset.css
│              │     └─ ._typography.css
│              └─ images
│                 └─ ._htmlstructure.png
├─ Frontend - ReactJS
│  ├─ Frontend - ReactJS
│  │  ├─ .DS_Store
│  │  ├─ .env
│  │  ├─ .env.example
│  │  ├─ .env.local
│  │  ├─ .npmrc
│  │  ├─ .prettierrc
│  │  ├─ components.json
│  │  ├─ index.html
│  │  ├─ package-lock.json
│  │  ├─ package.json
│  │  ├─ postcss.config.js
│  │  ├─ public
│  │  │  ├─ favicon.ico
│  │  │  ├─ locales
│  │  │  │  ├─ ar
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ ar-EG
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ ar-OM
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ en
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ en-NZ
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ en-US
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ en-ZA
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ es
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ fr
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ hi
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ pl
│  │  │  │  │  └─ common.json
│  │  │  │  ├─ pt-BR
│  │  │  │  │  └─ common.json
│  │  │  │  └─ vi
│  │  │  │     └─ common.json
│  │  │  ├─ placeholder.svg
│  │  │  └─ robots.txt
│  │  ├─ README.md
│  │  ├─ src
│  │  │  ├─ App.css
│  │  │  ├─ App.tsx
│  │  │  ├─ components
│  │  │  │  ├─ ApiTest.tsx
│  │  │  │  ├─ ClinicPermissionDebug.tsx
│  │  │  │  ├─ ClinicSwitcher.tsx
│  │  │  │  ├─ ErrorHandler.tsx
│  │  │  │  ├─ features
│  │  │  │  │  ├─ FeatureCards.tsx
│  │  │  │  │  └─ FeaturesShowcase.tsx
│  │  │  │  ├─ layout
│  │  │  │  │  ├─ DashboardLayout.tsx
│  │  │  │  │  ├─ PublicHeader.tsx
│  │  │  │  │  ├─ Sidebar.tsx
│  │  │  │  │  └─ TopBar.tsx
│  │  │  │  ├─ modals
│  │  │  │  │  ├─ AddCategoryModal.tsx
│  │  │  │  │  ├─ AddClinicModal.tsx
│  │  │  │  │  ├─ AddDepartmentModal.tsx
│  │  │  │  │  ├─ AddExpenseModal.tsx
│  │  │  │  │  ├─ AddItemModal.tsx
│  │  │  │  │  ├─ AddLabVendorModal.tsx
│  │  │  │  │  ├─ AddLeadModal.tsx
│  │  │  │  │  ├─ AddMethodologyModal.tsx
│  │  │  │  │  ├─ AddNewTestModal.tsx
│  │  │  │  │  ├─ AddPatientModal.tsx
│  │  │  │  │  ├─ AddSampleTypeModal.tsx
│  │  │  │  │  ├─ AddServiceModal.tsx
│  │  │  │  │  ├─ AddStaffModal.tsx
│  │  │  │  │  ├─ AddTestModal.tsx
│  │  │  │  │  ├─ AddTurnaroundTimeModal.tsx
│  │  │  │  │  ├─ AdvancedFiltersModal.tsx
│  │  │  │  │  ├─ BillingPaymentsModal.tsx
│  │  │  │  │  ├─ ContractDetailsModal.tsx
│  │  │  │  │  ├─ ConvertLeadModal.tsx
│  │  │  │  │  ├─ CreateInvoiceModal.tsx
│  │  │  │  │  ├─ DeleteConfirmModal.tsx
│  │  │  │  │  ├─ DeleteInvoiceModal.tsx
│  │  │  │  │  ├─ EditCategoryModal.tsx
│  │  │  │  │  ├─ EditClinicModal.tsx
│  │  │  │  │  ├─ EditDepartmentModal.tsx
│  │  │  │  │  ├─ EditExpenseModal.tsx
│  │  │  │  │  ├─ EditInvoiceModal.tsx
│  │  │  │  │  ├─ EditItemModal.tsx
│  │  │  │  │  ├─ EditLeadModal.tsx
│  │  │  │  │  ├─ EditMethodologyModal.tsx
│  │  │  │  │  ├─ EditPrescriptionModal.tsx
│  │  │  │  │  ├─ EditStaffModal.tsx
│  │  │  │  │  ├─ EditTestModal.tsx
│  │  │  │  │  ├─ EditTestReportModal.tsx
│  │  │  │  │  ├─ EditTurnaroundTimeModal.tsx
│  │  │  │  │  ├─ EditVendorModal.tsx
│  │  │  │  │  ├─ ExportModal.tsx
│  │  │  │  │  ├─ ManageScheduleModal.tsx
│  │  │  │  │  ├─ NewAppointmentModal.tsx
│  │  │  │  │  ├─ NewOdontogramModal.tsx
│  │  │  │  │  ├─ NewPrescriptionModal.tsx
│  │  │  │  │  ├─ OdontogramDetailModal.tsx
│  │  │  │  │  ├─ OdontogramHistoryModal.tsx
│  │  │  │  │  ├─ OrderNewTestModal.tsx
│  │  │  │  │  ├─ PatientDetailsModal.tsx
│  │  │  │  │  ├─ PrescriptionDetailModal.tsx
│  │  │  │  │  ├─ RecordTestReportModal.tsx
│  │  │  │  │  ├─ SettingsModal.tsx
│  │  │  │  │  ├─ TestHistoryModal.tsx
│  │  │  │  │  ├─ ToothConditionModal.tsx
│  │  │  │  │  ├─ UpdateSalaryModal.tsx
│  │  │  │  │  ├─ ViewCategoryModal.tsx
│  │  │  │  │  ├─ ViewClinicModal.tsx
│  │  │  │  │  ├─ ViewDepartmentModal.tsx
│  │  │  │  │  ├─ ViewDetailsModal.tsx
│  │  │  │  │  ├─ ViewExpenseModal.tsx
│  │  │  │  │  ├─ ViewInvoiceModal.tsx
│  │  │  │  │  ├─ ViewLeadModal.tsx
│  │  │  │  │  ├─ ViewMethodologyModal.tsx
│  │  │  │  │  ├─ ViewPaymentModal.tsx
│  │  │  │  │  ├─ ViewStaffModal.tsx
│  │  │  │  │  ├─ ViewTestModal.tsx
│  │  │  │  │  ├─ ViewTestReportModal.tsx
│  │  │  │  │  ├─ ViewTurnaroundTimeModal.tsx
│  │  │  │  │  └─ ViewVendorDetailsModal.tsx
│  │  │  │  ├─ odontogram
│  │  │  │  │  └─ ToothChart.tsx
│  │  │  │  ├─ ProtectedRoute.tsx
│  │  │  │  ├─ RequirePermission.tsx
│  │  │  │  ├─ RequireRole.tsx
│  │  │  │  └─ ui
│  │  │  │     ├─ accordion.tsx
│  │  │  │     ├─ alert-dialog.tsx
│  │  │  │     ├─ alert.tsx
│  │  │  │     ├─ aspect-ratio.tsx
│  │  │  │     ├─ avatar.tsx
│  │  │  │     ├─ badge.tsx
│  │  │  │     ├─ breadcrumb.tsx
│  │  │  │     ├─ button.tsx
│  │  │  │     ├─ calendar.tsx
│  │  │  │     ├─ card.tsx
│  │  │  │     ├─ carousel.tsx
│  │  │  │     ├─ chart.tsx
│  │  │  │     ├─ checkbox.tsx
│  │  │  │     ├─ collapsible.tsx
│  │  │  │     ├─ command.tsx
│  │  │  │     ├─ confirmation-dialog.tsx
│  │  │  │     ├─ context-menu.tsx
│  │  │  │     ├─ CurrencyDisplay.tsx
│  │  │  │     ├─ CurrencySelector.tsx
│  │  │  │     ├─ dialog.tsx
│  │  │  │     ├─ DirectionToggle.tsx
│  │  │  │     ├─ drawer.tsx
│  │  │  │     ├─ dropdown-menu.tsx
│  │  │  │     ├─ ErrorBoundary.tsx
│  │  │  │     ├─ form.tsx
│  │  │  │     ├─ hover-card.tsx
│  │  │  │     ├─ input-otp.tsx
│  │  │  │     ├─ input.tsx
│  │  │  │     ├─ label.tsx
│  │  │  │     ├─ LanguageSelector.tsx
│  │  │  │     ├─ menubar.tsx
│  │  │  │     ├─ navigation-menu.tsx
│  │  │  │     ├─ pagination.tsx
│  │  │  │     ├─ popover.tsx
│  │  │  │     ├─ progress.tsx
│  │  │  │     ├─ radio-group.tsx
│  │  │  │     ├─ resizable.tsx
│  │  │  │     ├─ responsive-container.tsx
│  │  │  │     ├─ scroll-area.tsx
│  │  │  │     ├─ select.tsx
│  │  │  │     ├─ separator.tsx
│  │  │  │     ├─ sheet.tsx
│  │  │  │     ├─ sidebar.tsx
│  │  │  │     ├─ skeleton.tsx
│  │  │  │     ├─ slider.tsx
│  │  │  │     ├─ sonner.tsx
│  │  │  │     ├─ switch.tsx
│  │  │  │     ├─ table.tsx
│  │  │  │     ├─ tabs.tsx
│  │  │  │     ├─ textarea.tsx
│  │  │  │     ├─ theme-toggle-enhanced.tsx
│  │  │  │     ├─ theme-toggle.tsx
│  │  │  │     ├─ toast.tsx
│  │  │  │     ├─ toaster.tsx
│  │  │  │     ├─ toggle-group.tsx
│  │  │  │     ├─ toggle.tsx
│  │  │  │     ├─ tooltip.tsx
│  │  │  │     └─ use-toast.ts
│  │  │  ├─ contexts
│  │  │  │  ├─ AuthContext.tsx
│  │  │  │  ├─ ClinicContext.tsx
│  │  │  │  ├─ CurrencyContext.tsx
│  │  │  │  └─ ThemeContext.tsx
│  │  │  ├─ hooks
│  │  │  │  ├─ use-mobile.tsx
│  │  │  │  ├─ use-toast.ts
│  │  │  │  ├─ useApi.ts
│  │  │  │  ├─ useApiData.ts
│  │  │  │  ├─ useCurrencyFormat.ts
│  │  │  │  ├─ useDashboard.ts
│  │  │  │  ├─ useDemoUsers.ts
│  │  │  │  ├─ useModalPointerEvents.ts
│  │  │  │  ├─ useSettings.ts
│  │  │  │  ├─ useStaff.ts
│  │  │  │  └─ useTraining.ts
│  │  │  ├─ i18n.ts
│  │  │  ├─ index.css
│  │  │  ├─ lib
│  │  │  │  ├─ api
│  │  │  │  │  └─ training.ts
│  │  │  │  ├─ demoData.ts
│  │  │  │  ├─ utils.spec.ts
│  │  │  │  └─ utils.ts
│  │  │  ├─ main.tsx
│  │  │  ├─ pages
│  │  │  │  ├─ auth
│  │  │  │  │  ├─ ForgotPassword.tsx
│  │  │  │  │  ├─ Login.tsx
│  │  │  │  │  └─ Register.tsx
│  │  │  │  ├─ ClinicSelection.tsx
│  │  │  │  ├─ dashboard
│  │  │  │  │  ├─ AdminDashboard.tsx
│  │  │  │  │  ├─ ai-test-analysis
│  │  │  │  │  │  └─ AITestAnalysis.tsx
│  │  │  │  │  ├─ ai-test-comparison
│  │  │  │  │  │  └─ AITestComparison.tsx
│  │  │  │  │  ├─ analytics
│  │  │  │  │  │  └─ Analytics.tsx
│  │  │  │  │  ├─ appointments
│  │  │  │  │  │  └─ Appointments.tsx
│  │  │  │  │  ├─ billing
│  │  │  │  │  │  └─ Billing.tsx
│  │  │  │  │  ├─ calendar
│  │  │  │  │  │  └─ Calendar.tsx
│  │  │  │  │  ├─ clinics
│  │  │  │  │  │  └─ Clinics.tsx
│  │  │  │  │  ├─ Dashboard.tsx
│  │  │  │  │  ├─ departments
│  │  │  │  │  │  └─ Departments.tsx
│  │  │  │  │  ├─ DoctorDashboard.tsx
│  │  │  │  │  ├─ expenses
│  │  │  │  │  │  └─ Expenses.tsx
│  │  │  │  │  ├─ inventory
│  │  │  │  │  │  └─ Inventory.tsx
│  │  │  │  │  ├─ invoices
│  │  │  │  │  │  └─ Invoices.tsx
│  │  │  │  │  ├─ lab-vendors
│  │  │  │  │  │  └─ LabVendors.tsx
│  │  │  │  │  ├─ leads
│  │  │  │  │  │  └─ Leads.tsx
│  │  │  │  │  ├─ odontograms
│  │  │  │  │  │  └─ Odontograms.tsx
│  │  │  │  │  ├─ patients
│  │  │  │  │  │  └─ Patients.tsx
│  │  │  │  │  ├─ payments
│  │  │  │  │  │  └─ Payments.tsx
│  │  │  │  │  ├─ payroll
│  │  │  │  │  │  └─ Payroll.tsx
│  │  │  │  │  ├─ performance
│  │  │  │  │  │  └─ Performance.tsx
│  │  │  │  │  ├─ permissions
│  │  │  │  │  │  └─ Permissions.tsx
│  │  │  │  │  ├─ prescriptions
│  │  │  │  │  │  └─ Prescriptions.tsx
│  │  │  │  │  ├─ profile
│  │  │  │  │  │  └─ Profile.tsx
│  │  │  │  │  ├─ ReceptionistDashboard.tsx
│  │  │  │  │  ├─ services
│  │  │  │  │  │  └─ Services.tsx
│  │  │  │  │  ├─ settings
│  │  │  │  │  ├─ staff
│  │  │  │  │  │  └─ Staff.tsx
│  │  │  │  │  ├─ test-modules
│  │  │  │  │  │  ├─ category
│  │  │  │  │  │  │  └─ Category.tsx
│  │  │  │  │  │  ├─ methodology
│  │  │  │  │  │  │  └─ Methodology.tsx
│  │  │  │  │  │  ├─ sample-type
│  │  │  │  │  │  │  └─ SampleType.tsx
│  │  │  │  │  │  └─ turnaround-time
│  │  │  │  │  │     └─ TurnaroundTime.tsx
│  │  │  │  │  ├─ test-reports
│  │  │  │  │  │  └─ TestReports.tsx
│  │  │  │  │  ├─ tests
│  │  │  │  │  │  └─ Tests.tsx
│  │  │  │  │  └─ xray-analysis
│  │  │  │  │     └─ XrayAnalysis.tsx
│  │  │  │  ├─ Features.tsx
│  │  │  │  ├─ Index.tsx
│  │  │  │  ├─ NotFound.tsx
│  │  │  │  └─ public
│  │  │  │     └─ PublicAppointments.tsx
│  │  │  ├─ services
│  │  │  │  ├─ api
│  │  │  │  │  ├─ appointmentApi.ts
│  │  │  │  │  ├─ expenseApi.ts
│  │  │  │  │  ├─ labVendorApi.ts
│  │  │  │  │  ├─ odontogramApi.ts
│  │  │  │  │  ├─ performanceApi.ts
│  │  │  │  │  ├─ serviceApi.ts
│  │  │  │  │  └─ userApi.ts
│  │  │  │  └─ api.ts
│  │  │  ├─ types
│  │  │  │  └─ index.ts
│  │  │  ├─ utils
│  │  │  │  ├─ cookies.ts
│  │  │  │  ├─ departments.ts
│  │  │  │  ├─ errorHandler.ts
│  │  │  │  ├─ prescriptionPrint.ts
│  │  │  │  └─ printExport.ts
│  │  │  └─ vite-env.d.ts
│  │  ├─ tailwind.config.ts
│  │  ├─ tsconfig.app.json
│  │  ├─ tsconfig.json
│  │  ├─ tsconfig.node.json
│  │  ├─ vercel.json
│  │  └─ vite.config.ts
│  └─ __MACOSX
│     └─ Frontend - ReactJS
│        ├─ ._.DS_Store
│        ├─ ._.env
│        ├─ ._.env.example
│        ├─ ._.env.local
│        ├─ ._.npmrc
│        ├─ ._.prettierrc
│        ├─ ._components.json
│        ├─ ._index.html
│        ├─ ._package-lock.json
│        ├─ ._package.json
│        ├─ ._postcss.config.js
│        ├─ ._public
│        ├─ ._README.md
│        ├─ ._src
│        ├─ ._tailwind.config.ts
│        ├─ ._tsconfig.app.json
│        ├─ ._tsconfig.json
│        ├─ ._tsconfig.node.json
│        ├─ ._vercel.json
│        ├─ ._vite.config.ts
│        ├─ public
│        │  ├─ ._favicon.ico
│        │  ├─ ._locales
│        │  ├─ ._placeholder.svg
│        │  ├─ ._robots.txt
│        │  └─ locales
│        │     ├─ ._ar
│        │     ├─ ._ar-EG
│        │     ├─ ._ar-OM
│        │     ├─ ._en
│        │     ├─ ._en-NZ
│        │     ├─ ._en-US
│        │     ├─ ._en-ZA
│        │     ├─ ._es
│        │     ├─ ._fr
│        │     ├─ ._hi
│        │     ├─ ._pl
│        │     ├─ ._pt-BR
│        │     ├─ ._vi
│        │     ├─ ar
│        │     │  └─ ._common.json
│        │     ├─ ar-EG
│        │     │  └─ ._common.json
│        │     ├─ ar-OM
│        │     │  └─ ._common.json
│        │     ├─ en
│        │     │  └─ ._common.json
│        │     ├─ en-NZ
│        │     │  └─ ._common.json
│        │     ├─ en-US
│        │     │  └─ ._common.json
│        │     ├─ en-ZA
│        │     │  └─ ._common.json
│        │     ├─ es
│        │     │  └─ ._common.json
│        │     ├─ fr
│        │     │  └─ ._common.json
│        │     ├─ hi
│        │     │  └─ ._common.json
│        │     ├─ pl
│        │     │  └─ ._common.json
│        │     ├─ pt-BR
│        │     │  └─ ._common.json
│        │     └─ vi
│        │        └─ ._common.json
│        └─ src
│           ├─ ._App.css
│           ├─ ._App.tsx
│           ├─ ._components
│           ├─ ._contexts
│           ├─ ._hooks
│           ├─ ._i18n.ts
│           ├─ ._index.css
│           ├─ ._lib
│           ├─ ._main.tsx
│           ├─ ._pages
│           ├─ ._services
│           ├─ ._types
│           ├─ ._utils
│           ├─ ._vite-env.d.ts
│           ├─ components
│           │  ├─ ._ApiTest.tsx
│           │  ├─ ._ClinicPermissionDebug.tsx
│           │  ├─ ._ClinicSwitcher.tsx
│           │  ├─ ._ErrorHandler.tsx
│           │  ├─ ._features
│           │  ├─ ._layout
│           │  ├─ ._modals
│           │  ├─ ._odontogram
│           │  ├─ ._ProtectedRoute.tsx
│           │  ├─ ._RequirePermission.tsx
│           │  ├─ ._RequireRole.tsx
│           │  ├─ ._ui
│           │  ├─ features
│           │  │  ├─ ._FeatureCards.tsx
│           │  │  └─ ._FeaturesShowcase.tsx
│           │  ├─ layout
│           │  │  ├─ ._DashboardLayout.tsx
│           │  │  ├─ ._PublicHeader.tsx
│           │  │  ├─ ._Sidebar.tsx
│           │  │  └─ ._TopBar.tsx
│           │  ├─ modals
│           │  │  ├─ ._AddCategoryModal.tsx
│           │  │  ├─ ._AddClinicModal.tsx
│           │  │  ├─ ._AddDepartmentModal.tsx
│           │  │  ├─ ._AddExpenseModal.tsx
│           │  │  ├─ ._AddItemModal.tsx
│           │  │  ├─ ._AddLabVendorModal.tsx
│           │  │  ├─ ._AddLeadModal.tsx
│           │  │  ├─ ._AddMethodologyModal.tsx
│           │  │  ├─ ._AddNewTestModal.tsx
│           │  │  ├─ ._AddPatientModal.tsx
│           │  │  ├─ ._AddSampleTypeModal.tsx
│           │  │  ├─ ._AddServiceModal.tsx
│           │  │  ├─ ._AddStaffModal.tsx
│           │  │  ├─ ._AddTestModal.tsx
│           │  │  ├─ ._AddTurnaroundTimeModal.tsx
│           │  │  ├─ ._AdvancedFiltersModal.tsx
│           │  │  ├─ ._BillingPaymentsModal.tsx
│           │  │  ├─ ._ContractDetailsModal.tsx
│           │  │  ├─ ._ConvertLeadModal.tsx
│           │  │  ├─ ._CreateInvoiceModal.tsx
│           │  │  ├─ ._DeleteConfirmModal.tsx
│           │  │  ├─ ._DeleteInvoiceModal.tsx
│           │  │  ├─ ._EditCategoryModal.tsx
│           │  │  ├─ ._EditClinicModal.tsx
│           │  │  ├─ ._EditDepartmentModal.tsx
│           │  │  ├─ ._EditExpenseModal.tsx
│           │  │  ├─ ._EditInvoiceModal.tsx
│           │  │  ├─ ._EditItemModal.tsx
│           │  │  ├─ ._EditLeadModal.tsx
│           │  │  ├─ ._EditMethodologyModal.tsx
│           │  │  ├─ ._EditPrescriptionModal.tsx
│           │  │  ├─ ._EditStaffModal.tsx
│           │  │  ├─ ._EditTestModal.tsx
│           │  │  ├─ ._EditTestReportModal.tsx
│           │  │  ├─ ._EditTurnaroundTimeModal.tsx
│           │  │  ├─ ._EditVendorModal.tsx
│           │  │  ├─ ._ExportModal.tsx
│           │  │  ├─ ._ManageScheduleModal.tsx
│           │  │  ├─ ._NewAppointmentModal.tsx
│           │  │  ├─ ._NewOdontogramModal.tsx
│           │  │  ├─ ._NewPrescriptionModal.tsx
│           │  │  ├─ ._OdontogramDetailModal.tsx
│           │  │  ├─ ._OdontogramHistoryModal.tsx
│           │  │  ├─ ._OrderNewTestModal.tsx
│           │  │  ├─ ._PatientDetailsModal.tsx
│           │  │  ├─ ._PrescriptionDetailModal.tsx
│           │  │  ├─ ._RecordTestReportModal.tsx
│           │  │  ├─ ._SettingsModal.tsx
│           │  │  ├─ ._TestHistoryModal.tsx
│           │  │  ├─ ._ToothConditionModal.tsx
│           │  │  ├─ ._UpdateSalaryModal.tsx
│           │  │  ├─ ._ViewCategoryModal.tsx
│           │  │  ├─ ._ViewClinicModal.tsx
│           │  │  ├─ ._ViewDepartmentModal.tsx
│           │  │  ├─ ._ViewDetailsModal.tsx
│           │  │  ├─ ._ViewExpenseModal.tsx
│           │  │  ├─ ._ViewInvoiceModal.tsx
│           │  │  ├─ ._ViewLeadModal.tsx
│           │  │  ├─ ._ViewMethodologyModal.tsx
│           │  │  ├─ ._ViewPaymentModal.tsx
│           │  │  ├─ ._ViewStaffModal.tsx
│           │  │  ├─ ._ViewTestModal.tsx
│           │  │  ├─ ._ViewTestReportModal.tsx
│           │  │  ├─ ._ViewTurnaroundTimeModal.tsx
│           │  │  └─ ._ViewVendorDetailsModal.tsx
│           │  ├─ odontogram
│           │  │  └─ ._ToothChart.tsx
│           │  └─ ui
│           │     ├─ ._accordion.tsx
│           │     ├─ ._alert-dialog.tsx
│           │     ├─ ._alert.tsx
│           │     ├─ ._aspect-ratio.tsx
│           │     ├─ ._avatar.tsx
│           │     ├─ ._badge.tsx
│           │     ├─ ._breadcrumb.tsx
│           │     ├─ ._button.tsx
│           │     ├─ ._calendar.tsx
│           │     ├─ ._card.tsx
│           │     ├─ ._carousel.tsx
│           │     ├─ ._chart.tsx
│           │     ├─ ._checkbox.tsx
│           │     ├─ ._collapsible.tsx
│           │     ├─ ._command.tsx
│           │     ├─ ._confirmation-dialog.tsx
│           │     ├─ ._context-menu.tsx
│           │     ├─ ._CurrencyDisplay.tsx
│           │     ├─ ._CurrencySelector.tsx
│           │     ├─ ._dialog.tsx
│           │     ├─ ._DirectionToggle.tsx
│           │     ├─ ._drawer.tsx
│           │     ├─ ._dropdown-menu.tsx
│           │     ├─ ._ErrorBoundary.tsx
│           │     ├─ ._form.tsx
│           │     ├─ ._hover-card.tsx
│           │     ├─ ._input-otp.tsx
│           │     ├─ ._input.tsx
│           │     ├─ ._label.tsx
│           │     ├─ ._LanguageSelector.tsx
│           │     ├─ ._menubar.tsx
│           │     ├─ ._navigation-menu.tsx
│           │     ├─ ._pagination.tsx
│           │     ├─ ._popover.tsx
│           │     ├─ ._progress.tsx
│           │     ├─ ._radio-group.tsx
│           │     ├─ ._resizable.tsx
│           │     ├─ ._responsive-container.tsx
│           │     ├─ ._scroll-area.tsx
│           │     ├─ ._select.tsx
│           │     ├─ ._separator.tsx
│           │     ├─ ._sheet.tsx
│           │     ├─ ._sidebar.tsx
│           │     ├─ ._skeleton.tsx
│           │     ├─ ._slider.tsx
│           │     ├─ ._sonner.tsx
│           │     ├─ ._switch.tsx
│           │     ├─ ._table.tsx
│           │     ├─ ._tabs.tsx
│           │     ├─ ._textarea.tsx
│           │     ├─ ._theme-toggle-enhanced.tsx
│           │     ├─ ._theme-toggle.tsx
│           │     ├─ ._toast.tsx
│           │     ├─ ._toaster.tsx
│           │     ├─ ._toggle-group.tsx
│           │     ├─ ._toggle.tsx
│           │     ├─ ._tooltip.tsx
│           │     └─ ._use-toast.ts
│           ├─ contexts
│           │  ├─ ._AuthContext.tsx
│           │  ├─ ._ClinicContext.tsx
│           │  ├─ ._CurrencyContext.tsx
│           │  └─ ._ThemeContext.tsx
│           ├─ hooks
│           │  ├─ ._use-mobile.tsx
│           │  ├─ ._use-toast.ts
│           │  ├─ ._useApi.ts
│           │  ├─ ._useApiData.ts
│           │  ├─ ._useCurrencyFormat.ts
│           │  ├─ ._useDashboard.ts
│           │  ├─ ._useDemoUsers.ts
│           │  ├─ ._useModalPointerEvents.ts
│           │  ├─ ._useSettings.ts
│           │  ├─ ._useStaff.ts
│           │  └─ ._useTraining.ts
│           ├─ lib
│           │  ├─ ._api
│           │  ├─ ._demoData.ts
│           │  ├─ ._utils.spec.ts
│           │  ├─ ._utils.ts
│           │  └─ api
│           │     └─ ._training.ts
│           ├─ pages
│           │  ├─ ._auth
│           │  ├─ ._ClinicSelection.tsx
│           │  ├─ ._dashboard
│           │  ├─ ._Features.tsx
│           │  ├─ ._Index.tsx
│           │  ├─ ._NotFound.tsx
│           │  ├─ ._public
│           │  ├─ auth
│           │  │  ├─ ._ForgotPassword.tsx
│           │  │  ├─ ._Login.tsx
│           │  │  └─ ._Register.tsx
│           │  ├─ dashboard
│           │  │  ├─ ._AdminDashboard.tsx
│           │  │  ├─ ._ai-test-analysis
│           │  │  ├─ ._ai-test-comparison
│           │  │  ├─ ._analytics
│           │  │  ├─ ._appointments
│           │  │  ├─ ._billing
│           │  │  ├─ ._calendar
│           │  │  ├─ ._clinics
│           │  │  ├─ ._Dashboard.tsx
│           │  │  ├─ ._departments
│           │  │  ├─ ._DoctorDashboard.tsx
│           │  │  ├─ ._expenses
│           │  │  ├─ ._inventory
│           │  │  ├─ ._invoices
│           │  │  ├─ ._lab-vendors
│           │  │  ├─ ._leads
│           │  │  ├─ ._odontograms
│           │  │  ├─ ._patients
│           │  │  ├─ ._payments
│           │  │  ├─ ._payroll
│           │  │  ├─ ._performance
│           │  │  ├─ ._permissions
│           │  │  ├─ ._prescriptions
│           │  │  ├─ ._profile
│           │  │  ├─ ._ReceptionistDashboard.tsx
│           │  │  ├─ ._services
│           │  │  ├─ ._settings
│           │  │  ├─ ._staff
│           │  │  ├─ ._test-modules
│           │  │  ├─ ._test-reports
│           │  │  ├─ ._tests
│           │  │  ├─ ._xray-analysis
│           │  │  ├─ ai-test-analysis
│           │  │  │  └─ ._AITestAnalysis.tsx
│           │  │  ├─ ai-test-comparison
│           │  │  │  └─ ._AITestComparison.tsx
│           │  │  ├─ analytics
│           │  │  │  └─ ._Analytics.tsx
│           │  │  ├─ appointments
│           │  │  │  └─ ._Appointments.tsx
│           │  │  ├─ billing
│           │  │  │  └─ ._Billing.tsx
│           │  │  ├─ calendar
│           │  │  │  └─ ._Calendar.tsx
│           │  │  ├─ clinics
│           │  │  │  └─ ._Clinics.tsx
│           │  │  ├─ departments
│           │  │  │  └─ ._Departments.tsx
│           │  │  ├─ expenses
│           │  │  │  └─ ._Expenses.tsx
│           │  │  ├─ inventory
│           │  │  │  └─ ._Inventory.tsx
│           │  │  ├─ invoices
│           │  │  │  └─ ._Invoices.tsx
│           │  │  ├─ lab-vendors
│           │  │  │  └─ ._LabVendors.tsx
│           │  │  ├─ leads
│           │  │  │  └─ ._Leads.tsx
│           │  │  ├─ odontograms
│           │  │  │  └─ ._Odontograms.tsx
│           │  │  ├─ patients
│           │  │  │  └─ ._Patients.tsx
│           │  │  ├─ payments
│           │  │  │  └─ ._Payments.tsx
│           │  │  ├─ payroll
│           │  │  │  └─ ._Payroll.tsx
│           │  │  ├─ performance
│           │  │  │  └─ ._Performance.tsx
│           │  │  ├─ permissions
│           │  │  │  └─ ._Permissions.tsx
│           │  │  ├─ prescriptions
│           │  │  │  └─ ._Prescriptions.tsx
│           │  │  ├─ profile
│           │  │  │  └─ ._Profile.tsx
│           │  │  ├─ services
│           │  │  │  └─ ._Services.tsx
│           │  │  ├─ staff
│           │  │  │  └─ ._Staff.tsx
│           │  │  ├─ test-modules
│           │  │  │  ├─ ._category
│           │  │  │  ├─ ._methodology
│           │  │  │  ├─ ._sample-type
│           │  │  │  ├─ ._turnaround-time
│           │  │  │  ├─ category
│           │  │  │  │  └─ ._Category.tsx
│           │  │  │  ├─ methodology
│           │  │  │  │  └─ ._Methodology.tsx
│           │  │  │  ├─ sample-type
│           │  │  │  │  └─ ._SampleType.tsx
│           │  │  │  └─ turnaround-time
│           │  │  │     └─ ._TurnaroundTime.tsx
│           │  │  ├─ test-reports
│           │  │  │  └─ ._TestReports.tsx
│           │  │  ├─ tests
│           │  │  │  └─ ._Tests.tsx
│           │  │  └─ xray-analysis
│           │  │     └─ ._XrayAnalysis.tsx
│           │  └─ public
│           │     └─ ._PublicAppointments.tsx
│           ├─ services
│           │  ├─ ._api
│           │  ├─ ._api.ts
│           │  └─ api
│           │     ├─ ._appointmentApi.ts
│           │     ├─ ._expenseApi.ts
│           │     ├─ ._labVendorApi.ts
│           │     ├─ ._odontogramApi.ts
│           │     ├─ ._performanceApi.ts
│           │     ├─ ._serviceApi.ts
│           │     └─ ._userApi.ts
│           ├─ types
│           │  └─ ._index.ts
│           └─ utils
│              ├─ ._cookies.ts
│              ├─ ._departments.ts
│              ├─ ._errorHandler.ts
│              ├─ ._prescriptionPrint.ts
│              └─ ._printExport.ts
├─ nodemon.json
├─ Project Setup - Backend NodeJS.pdf
└─ Project Setup - Frontend ReactJS.pdf

```