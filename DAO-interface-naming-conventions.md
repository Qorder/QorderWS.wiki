All DAO interfaces must contain the above methods.

	boolean save(Object obj);
	boolean update(Object obj) throws BusinessDoesNotExistException;
	boolean delete(Object obj);
	Object findById(long objId) throws BusinessDoesNotExistException;



