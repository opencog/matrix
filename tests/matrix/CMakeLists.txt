INCLUDE_DIRECTORIES (
	${PROJECT_SOURCE_DIR}/opencog/atomspace
	${PROJECT_SOURCE_DIR}/opencog/guile
	${PROJECT_SOURCE_DIR}/opencog/util
)

LINK_DIRECTORIES(
	${PROJECT_BINARY_DIR}/opencog/atomspace
	${PROJECT_BINARY_DIR}/opencog/guile
	${PROJECT_BINARY_DIR}/opencog/util
)

LINK_LIBRARIES(
	${ATOMSPACE_LIBRARIES}
	${COGUTIL_LIBRARY}
)

# Check if RocksStorage is available by trying to load the Guile module
EXECUTE_PROCESS(
	COMMAND guile -c "(use-modules (opencog persist-rocks))"
	RESULT_VARIABLE ROCKS_MODULE_RESULT
	OUTPUT_QUIET ERROR_QUIET
)

IF (ROCKS_MODULE_RESULT EQUAL 0)
	SET(HAVE_ROCKS_STORAGE 1)
	ADD_DEFINITIONS(-DHAVE_ROCKS_STORAGE)
	MESSAGE(STATUS "RocksStorage found - enabling storage tests")
	ADD_CXXTEST(VectorAPIUTest)
ELSE ()
	MESSAGE(STATUS "RocksStorage not found - skipping storage tests")
ENDIF ()

ADD_GUILE_TEST(MarginalTest marginal-test.scm)
